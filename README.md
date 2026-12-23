# Erdős Problem #218: rises, ties and falls of consecutive prime gaps up to 10^12

With d_n = p_{n+1} − p_n, Erdős #218 asks whether d_{n+1} ≥ d_n and d_{n+1} ≤ d_n each hold for a set of n of
density 1/2, and whether d_n = d_{n+1} infinitely often. erdosproblemaday.com's working report (/report/218)
gives an exact two-sieve table through 10^9. This is finite data only: it says nothing about the densities.

As on the site, for x a power of 10 count the indices n with p_n ≤ x (the comparison uses p_{n+1}, p_{n+2}
even if they exceed x): G = #{d_{n+1} > d_n}, E = #{d_{n+1} = d_n}, L = #{d_{n+1} < d_n}, so π(x) = G + E + L.

**Result: the exact table extended from 10^9 to 10^12.**

| x | π(x) | G (rises) | E (ties) | L (falls) | (G+E)/π | (L+E)/π | G − L |
|---|---|---|---|---|---|---|---|
| 10^9 | 50,847,534 | 24,760,598 | 1,328,401 | 24,758,535 | 0.513082876350 | 0.513042304077 | +2,063 |
| 10^10 | 455,052,511 | 222,124,702 | 10,801,518 | 222,126,291 | 0.511866684326 | 0.511870176231 | −1,589 |
| 10^11 | 4,118,054,813 | 2,014,206,205 | 89,648,445 | 2,014,200,163 | 0.510885538327 | 0.510884071130 | +6,042 |
| 10^12 | 37,607,912,018 | 18,425,853,409 | 756,279,950 | 18,425,778,659 | 0.510055792244 | 0.510053804631 | +74,750 |

The 10^9 row is the site's, reproduced exactly (as are its rows 10^5 to 10^8).

- The weak-ascent and weak-descent proportions both keep falling slowly towards 1/2 (0.5130 → 0.5101), as the tie
  proportion E/π(x) falls: 0.02613, 0.02374, 0.02177, 0.02011.
- G − L changes sign between 10^9 and 10^10 and is back to positive at 10^11 and 10^12; |G − L|/π(x) is
  3.5·10^-6, 1.5·10^-6 and 2.0·10^-6 at 10^10, 10^11 and 10^12.
- Largest tie d_n = d_{n+1} = h with p_n ≤ x (each triple checked with sympy to be three consecutive primes):
  10^10: h = 168 at (5,558,570,323, 5,558,570,491, 5,558,570,659); 10^11: h = 198 at
  (50,284,155,091, 50,284,155,289, 50,284,155,487); 10^12: h = 228 at
  (374,787,490,691, 374,787,490,919, 374,787,491,147). The site's 10^9 value is h = 144.
- Most frequent tied gap sizes up to 10^12: 6 (256,847,339), 12 (168,957,988), 18 (111,091,276),
  30 (79,828,322), 24 (67,734,998), 36 (22,952,917), 42 (22,011,063), 48 (8,951,226), 60 (6,488,795),
  54 (5,694,765). Unlike at 10^9, ties of size 30 now outnumber ties of size 24.

## Method and checks

- `code/pg218.cpp` (primesieve v12.4) counts, for each chunk of 10^9 integers, the triples of consecutive primes
  inside the chunk; `code/combine218.py` adds the two triples across each chunk boundary and assigns each triple to
  the decade of p_n.
- `code/seqb218.c` is an independent sequential program with our own segmented sieve (no primesieve). Run to just
  past 10^11, it gives the same G, E, L and largest tie at 10^9, 10^10 and 10^11 (`logs/seqb218_independent_1e11.txt`).
- π(x) = G + E + L holds on every row, and π(10^12) = 37,607,912,018 is the known value.

Blind check: a separate Claude instance, given only the packages, wrote its own sieve from scratch and recomputed every claimed value it could reach (up to 2.54·10^11): no discrepancy.

Second session: another Claude session, on another machine, re-checked the three largest ties with its own Miller–Rabin test (deterministic below 3·10^24): each is three consecutive primes with equal gaps 168, 198 and 228.

Tools: Claude Opus 5.6 wrote and ran the programs and checks. No human check is claimed.
