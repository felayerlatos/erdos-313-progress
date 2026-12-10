# Erdős problem #313: partial search notes

**No new primary pseudoperfect number was certified in this project. The rank-16 search was stopped before exhaustion.** This is a handoff of finite computations, not a proof that odd primary pseudoperfect numbers do not exist, or a resolution of [Erdős problem #313](https://www.erdosproblems.com/313).

中文摘要：本仓只公开计算进度、可复用的搜索边界和未完成窗口，不上传原始账本、运行日志或整套 Lean。奇数 16 因子搜索未跑完；另一路 Martins 数延长实验在固定条件下排除了 $1\le d\le112$，$d=113$ 未决。

## 1. Odd primary pseudoperfect numbers with 16 prime factors

The search targeted odd $N$ with exactly 16 distinct prime factors and $1/N+\sum_{p\mid N}1/p=1$. There was no arbitrary upper cutoff on $N$. This is one finite-rank search, not the infinitude question. The rank-16 motivation comes from [characteristic-vector congruences for odd PPNs](https://doi.org/10.5281/zenodo.22085830).

### Search domain and previously checked subcases

- The candidate must contain $3,5,7$, at least one of $11,13$, and at least two of $11,13,17,19$. No-3 is excluded by the smallest possible completion. No-5 was checked by both an exact traversal and a separate CRT search (1,797 possible seven-prime tail products before factoring and filtering). The other omission subcases were checked using exact tail-product and tail-sum programs; some exclusion conditions overlap.
- Earlier runs recorded exclusion for the exact first-eight prefix `3,5,7,13,19,23,29,31`. The possible ninth primes are `37,41,43,47,53,59,61,67,71,73,79`. For the last seven ninth-prime choices (53 through 79 in this list), an exact BigInt replay checked 686,406 penultimate-prime choices without an integral last term. For the ninth-prime-37 branch, the twelve-term prefix `3,5,7,13,19,23,29,31,37,41,43,107` relies in part on a prior Mac coverage report (12,569 prefixes reported closed). The separate Windows run checked the 154 residual points, not all the upstream work.
- The independent frontier planner cross-checked **878 other eight-prime prefixes**, given these earlier exclusions. [frontier.csv](frontier.csv) lists those starting domains. It is a coverage **plan**, not a list of proved exclusions. The ninth-prime bounds in the CSV are inclusive coarse bounds; they do not assert that every integer in the interval is a candidate.

### Final paused ledger

Snapshot: **2026-12-10 18:56 UTC**, with no active worker at stop. The counts below come from a read-only tally after recording the final four interrupted windows, not from the slightly earlier status display.

| Work type | Marked done | Pending | Deferred/error | Split into other work |
| --- | ---: | ---: | ---: | ---: |
| Ordinary search windows | 101,997 | 100,758 | 27 | 247,948 |
| Tail factorization obligations | 641,110 | 115,561,557 | 0 | 0 |
| Prime/candidate gates | 0 | 6 | 0 | 20,818 |

These are scheduler row counts, not disjoint mathematical cases or an estimate of percentage complete. An ordinary scan receipt can leave hard tails that require separate factorization. A split, timeout, interrupted stream, or partial output does not exclude its window. The 27 [deferred/error windows](deferred-windows.csv) are a prioritization aid, **not** the complete remaining workload. In particular, the four final interrupted windows had no completion/coverage receipt; partial results were retained locally where available. No whole-rank independent final audit was completed.

### How the search was bounded and checked

For a prime prefix with product $P$ and deficit $a=P-\sum P/p$, appending a prime $q$ updates $(P,a)$ to $(Pq,aq-P)$. With $a>0$ and $k\ge2$ terms left, $aq>P$ and $aq\le kP+1$ give a finite interval. The largest possible reciprocal sum from the smallest allowed successors gives a further exact cutoff. For the final two primes $y<z$, the condition is
```math
(ay-P)(az-P)=P^2+a.
```
A complete, certified factorization, or a complete bounded search over the corresponding integer tails, permits exclusion. Candidate pairs still need exact integrality, ordering, primality, and substitution into the original equation.

The production pipeline combined native CPU exclusion of empty windows, batched GPU arithmetic for supported windows, and exact CPU/PARI checks or fallback. In one recorded same-input benchmark, six complete windows with cold starts took 78.10 s on CPU vs. 39.27 s on GPU (1.99×). The often larger gain (22.47 s vs. 0.211 s, about 106×) was for three selected, prewarmed subwindows, not for full enumeration, factorization and ingest. For larger runs, tail-factorization backlog and output ingestion mattered much more than a kernel benchmark. Track those separately; a fast scan is not final closure.

### What Lean checked

Five isolated modules were rerun under Lean 4.36.0 (Windows x64), all with exit code 0. These checked ordered-tail cutoff and exact last-term remainder lemmas; the finite certificate checker for ninth prime 73 (including rejection of a missing branch and an unsound cutoff); and the arithmetic and no-completion theorem for ninth prime 79. The two ninth-prime checks refer to the exact first-eight prefix above. The p9=73 result is a checker acceptance result; the p9=79 result is a scoped no-completion theorem. These checks did not verify the entire ledger, the GPU implementation, or every leaf of rank 16. The Lean sources and build artifacts are not included.

## 2. Separate computation: adding three primes to the Martins seed

Fix the even PPN
```math
N=2318487344461212044808266715505249967391337588451045543300838.
```
For an ordered three-new-prime extension $N<p<q<r$, put $c=p-N$ and $d=(p-N)(q-N)-N^2$. Then $d>0$, $1\le c\le2N$, $c\mid N^2+d$, $q=N+(N^2+d)/c$, and $dr=Npq+1$.

The recorded checks excluded all $c$ in this necessary range separately for each **$d=1,\ldots,112$**; they did not impose a smaller $c$-window. Assigning each $d$ to its first recorded exclusion gives 81 shared-factor exclusions, 14 nonsquare-congruence exclusions, 9 reciprocity exclusions, and 8 certified-divisor checks. For $d=109$, the five distinct prime factors of $N^2+109$ are:
```
89
1738727
71049263
6101001801081141613662541
80135937848029443723198786649630819065618318583510005458617634023950822036243797
```
The 16 of the 32 divisors that meet $c\le2N$ all fail the integrality check for $r$. The next unchecked-to-completion layer in the recorded sweep is **$d=113$**; larger $d$ are not excluded by this result. This is a fixed-seed extension experiment, separate from the odd rank-16 search.

## Reuse

The original notes and numeric exports in this repository are released under [CC0 1.0 Universal](LICENSE), with no attribution requested. Linked external material is not relicensed.
