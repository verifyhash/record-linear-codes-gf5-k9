# Five New Record Linear Codes over GF(5) of Dimension 9: [57, 9, 36]_5 and Derived [54, 9, 33]_5, [55, 9, 34]_5, [56, 9, 35]_5, [58, 9, 36]_5

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

An explicit **pure 3-block Projective Irreducible Quasi-Twisted (PIQT)** linear code **`[57, 9, 36]_5`** over $\mathbb{F}_5$ (block length $m = 19$, zero column extensions) together with four immediately derived codes (`[58, 9, 36]_5`, `[56, 9, 35]_5`, `[55, 9, 34]_5`, `[54, 9, 33]_5`) that **strictly improve five live lower bounds in Markus Grassl's `codetables.de`** (checked `2026-12-12`).

Every single code is **exhaustively verified across all $5^9 - 1 = 1,953,124$ nonzero codewords** by both a standalone zero-dependency C++20 odometer verifier (`verify_codes_gf5.cpp`) and an independent algebraic orbit-weight Python verifier (`verify_codes_gf5.py`).

## Verified Record Table (Live `codetables.de`, Checked `2026-12-12`)

| Field | Parameters $[n, k]_q$ | `codetables.de` (`lo..hi`, 2026-12-12) | **Our Proven $d$** | Improvement | Exact Nonzero $A_d$ | Codewords Verified | Derivation |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| $\mathbb{F}_5$ | **`[57, 9]_5`** | `35..39` | **`36`** | **`+1`** | `6,840` | `1,953,124` (all) | **Primitive pure 3-block PIQT ($m=19$)** |
| $\mathbb{F}_5$ | **`[58, 9]_5`** | `35..40` | **`36`** | **`+1`** | `1,216` | `1,953,124` (all) | Extended from `[57, 9, 36]_5` (`col = 183169`) |
| $\mathbb{F}_5$ | **`[56, 9]_5`** | `34..39` | **`35`** | **`+1`** | `4,320` | `1,953,124` (all) | Punctured 1 coordinate from `[57, 9, 36]_5` |
| $\mathbb{F}_5$ | **`[55, 9]_5`** | `33..38` | **`34`** | **`+1`** | `2,688` | `1,953,124` (all) | Punctured 2 coordinates from `[57, 9, 36]_5` |
| $\mathbb{F}_5$ | **`[54, 9]_5`** | `32..37` | **`33`** | **`+1`** | `1,656` | `1,953,124` (all) | Punctured 3 coordinates from `[57, 9, 36]_5` |

*(Note: **`[57, 9, 36]_5`** is the single newly discovered primitive quasi-twisted parent code; `[54, 9, 33]_5`, `[55, 9, 34]_5`, `[56, 9, 35]_5`, and `[58, 9, 36]_5` follow directly from `[57, 9, 36]_5` via standard puncturing and extension, matching `codetables.de` propagation rules. None of the distances are claimed to reach the upper bounds.)*

## Compact Algebraic Specification (`[57, 9, 36]_5`)

Let $(a_t)_{t \ge 0}$ be the maximum-length linear recurrence sequence over $\mathbb{F}_5$ of projective period $P = (5^9 - 1)/4 = 488,281$ defined by initial state $(0,0,0,0,0,0,0,0,1)$ and primitive feedback polynomial coefficients:
$$c = (3, 4, 2, 0, 1, 0, 3, 3, 3), \qquad a_t = \sum_{j=0}^{8} c_j a_{t - 9 + j} \pmod 5.$$
Since $m = 19$ is prime and $19 \mid 488,281$ with $N = P / 19 = 25,699$, the $9 \times 57$ generator matrix $G_{57}$ consists of `3` cyclic quasi-twisted blocks of `19` columns each, formed from consecutive state vectors $v(pos) = (a_{pos}, a_{pos+1}, \dots, a_{pos+8})^T$ at positions:
$$pos_{b, j} = (s_b + j \cdot 25,699) \bmod 488,281, \qquad s = (0, 16580, 22383), \quad j = 0, 1, \dots, 18.$$
Every nonzero codeword lies in a cyclic orbit of length $19$ (yielding $25,699$ projective orbits $\times 19 \times 4 = 1,953,124$ nonzero codewords), with proven minimum Hamming weight $d = 36$ and exact weight-36 multiplicity $A_{36} = 6,840$.

## Independent Verification (Python, C++20, Magma / SageMath)

```bash
sha256sum -c SHA256SUMS
python3 verify_codes_gf5.py
g++ -O3 -std=c++20 verify_codes_gf5.cpp -o verify_codes_gf5 && ./verify_codes_gf5
```

**SageMath / Magma one-liner check:** Load any `codes/gf5_n*_k9_d*.json` file, construct `C = LinearCode(Matrix(GF(5), data["G"]))`, and run `C.minimum_distance()` (SageMath) or `MinimumWeight(LinearCode<GF(5), n | G>)` (Magma).

## References

- M. Grassl, *Bounds on the minimum distance of linear codes and quantum codes*, Online available at `https://www.codetables.de` (accessed `2026-12-12`).
- N. Aydin, I. Siap, and D. K. Ray-Chaudhuri, *The structure of 1-generator quasi-twisted codes and new linear codes*, Designs, Codes and Cryptography **24**(3), 313–326 (2001).
- R. Daskalov and P. Hristov, *New quasi-twisted degenerate ternary linear codes* and subsequent quasi-twisted linear code constructions over $\mathbb{F}_5$ (IEEE Trans. Inf. Theory / Designs, Codes and Cryptography).
- VerifyHash, *Three New Record Linear Codes over GF(8) and GF(9): `[86, 8, 63]_8`, `[107, 8, 80]_8`, and `[110, 8, 84]_9`*, `doi:10.5281/zenodo.25116500` (2026).
