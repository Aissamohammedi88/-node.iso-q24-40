# node.iso-q24-40 — Port C++24 bit-exact de `natan_kfs_q24_40_v3` + contrat IPC (étape 1)

Livrable de l'« objectif 1 » du protocole node.iso : le **contrat binaire figé**
de l'arithmétique Q24.40 (portage bit-exact du module Fortran) et le premier
sous-système IPC (anneau SPSC zéro-copie aligné 64), validés par un harnais de
tests natifs exécuté sous CTest.

## Contenu

| Fichier | Rôle |
| --- | --- |
| `include/q24_40.hpp` | Port C++ complet du module Fortran (constexpr, zéro FPU, zéro allocation) |
| `include/ipc_ring.hpp` | Contrat IPC « étape 1 » : anneau SPSC zéro-copie, en-têtes figés, CRC32c |
| `tests/test_q24_40.cpp` | 1 323 vecteurs golden + 8 static_assert + propriété de résidu |
| `tests/gen_golden.py` | Générateur Python (graine fixe) = second juge indépendant du port |
| `tests/golden_q24_40.inc` | Vecteurs attendus générés (à ne pas éditer à la main) |
| `tests/test_ipc_ring.cpp` | Contrat, FIFO/wrap, SPSC 50 000 msgs, corruption CRC |
| `tools/qcalc.cpp` | CLI : résout `x² + p·x = q`, impression Q24.40 sans FPU |
| `fortran/*.f90` | Original + driver de contre-validation (gfortran requis) |
| `CMakeLists.txt`, `build.sh` | Construction reproductible (CMake ≥ 3.16, g++ ≥ 13) |
| `VERIFICATION.md` | Résultats d'exécution, empreintes SHA-256, méthode |

## Construction et tests

```bash
./build.sh                # configure + compile + ctest + exemple canonique
# ou manuellement :
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
ctest --test-dir build --output-on-failure
./build/qcalc 2 8 --raw --verify
```

Exigences : g++ ≥ 13 (compilé/testé avec 14.2, `-std=c++26` — C++24 n'est pas
encore exposé par g++ ; toutes les fonctionnalités utilisées sont conformes
C++20/24), CMake ≥ 3.16, POSIX threads.

## Sémantique portée (mapping Fortran → C++)

| Fortran (`natan_kfs_q24_40_v3`) | C++ (`kfs::q24_40`) |
| --- | --- |
| `Q_OK / Q_OVERFLOW / Q_DOMAIN` | `enum class Status : int {Ok=0, Overflow=1, Domain=2}` |
| `q24_40_t%raw` | `struct Q { std::int64_t raw; }` |
| `u128_t(hi,lo)` | `struct U128 { std::uint64_t hi, lo; }` |
| `u64_lt` / `ge_u128` | `u64_lt` / `ge_u128` (xor bit de signe **puis comparaison signée**) |
| `from_int`, `q_add`, `q_sub` | idem, statut en argument de sortie |
| `q_half` (ishft logique) | décalage **logique** `uint64 >> 1` (pas signé) |
| `mul_u64` (morceaux 32 bits) | idem, produit 64×64→128 sans `__int128` |
| `q_mul` (seuil `prod.hi ≥ 2³⁹`) | idem, débordement → `Status::Overflow` |
| `isqrt_u128` (63 itérations) | idem, boucle k=62→0, retenues exactes |
| `q_sqrt_o1` (mise à l'échelle 2⁴⁰) | idem (`hi = raw >> 24`, `lo = raw << 40`) |
| `solve_khwarizmi_q24_40` | `solve_khwarizmi` (constexpr) + alias `_q24_40` |
| `q_verify_residual` | idem |

Deux pièges de portage documentés dans l'en-tête et interceptés par les tests :

1. **`ISHFT` est un décalage logique** (remplissage zéro) même sur valeur négative
   — `q_half` d'un brut négatif n'est PAS une division signée par deux.
2. **La comparaison « non signée » du Fortran** passe par `ieor(a, SIGN_BIT)`
   comparé en **signé** ; en C++ il faut re-caster en `int64_t` après le xor,
   sinon on compare non signé des valeurs déjà basculées (double bascule).

## Contrat IPC (étape 1 du protocole)

Mise en page figée, alignée 64 octets :

```
[ RingHeader 64o ][ head 64o ][ tail 64o ][ SlotHeader 64o | charge utile ] × capacité
```

- `head` écrit uniquement par le producteur, `tail` uniquement par le
  consommateur (cache-lines séparées, faux partage évité) — compteurs
  `std::atomic<uint64_t>` construits par placement-new **dans le tampon** :
  deux vues (ou deux processus via `mmap`) observent le même état.
- SPSC strict : un producteur, un consommateur. `acquire/commit` côté
  producteur, `peek/release` côté consommateur, ordonnancement
  acquire/release. Charge utile variable ≤ 4 096 octets, CRC32c par slot.
- Codes d'erreur signés à la errno : `0` OK, `1` « réessayer » (plein/vide),
  négatifs = erreurs (`Invalid`, `NoMem`, `BadMagic`, `BadVersion`, `BadSlot`,
  `BadCrc`, `NotPowerOf2`).
- Capacité puissance de deux ; indices modulo capacité ; zéro copie
  (le consommateur lit la charge en place), zéro sérialisation JSON.

## Contre-validation Fortran

La sandbox ne dispose pas de gfortran. Le dossier `fortran/` contient
l'original inchangé et `check_against_port.f90`, driver qui rejoue les 27
vecteurs de bord du golden et imprime `p q status r_neg r_pos`. Sur toute
machine avec gfortran :

```bash
cd fortran
gfortran -std=f2008 -O2 -c natan_kfs_q24_40_v3.f90
gfortran -O2 check_against_port.f90 natan_kfs_q24_40_v3.o -o check
./check   # à comparer champ à champ aux 27 premières entrées de golden_q24_40.inc
```

Dans la sandbox, le second juge est `tests/gen_golden.py` (Python 3, précision
entière arbitraire) : il a lui-même reproduit la sémantique Fortran à partir du
source et a intercepté un bug réel de mon port (décomposition 128 bits du
produit) avant livraison.
