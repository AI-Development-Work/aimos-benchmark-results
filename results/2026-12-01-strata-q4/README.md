# Strata 0.1.70, Qwen3.8-Flash-Next UD-Q4_K_XL (1-2 Dec 2026)

Single-model speed and memory test, complete. Setup: Dell T7920, 2x RTX PRO 6000 Blackwell Max-Q 96 GB, 512 GB DDR4. Context 262144, 4 parallel slots, int8 KV, vision off. The first combination fit, so the smaller-context fallbacks were not needed. No out-of-memory errors in either phase.

| Test | No MTP | MTP |
|---|---|---|
| Ready after | ~390 s (first start) | ~80 s |
| Single request, 1K prompt, decode tok/s | 144.0 | 143.8 |
| Single request, 16K prompt, decode tok/s | 138.9 | 197.0 |
| 4 concurrent, total decode tok/s | 271.3 | 266.7 |
| 8 concurrent (4 slots, rest queue), tok/s over wall-clock | 211.7 | 211.1 |
| Prompt reading 4K / 32K / 128K / 250K, tok/s | 4,874 / 6,504 / 5,976 / 5,277 | 5,374 / 6,525 / 5,963 / 5,209 |
| GPU memory | 96,706 and 94,178 of 97,887 MiB | not recorded separately |

Reading: MTP did not help at 1K or under concurrency here; the 16K single request ran 42% faster, but that is one sample and the gain may depend on prompt content. Prompt reading is unchanged by MTP.

Spreadsheet: `strata-q4-results.xlsx` (both phases and a comparison tab). One run per phase; treat differences of a few percent as noise.
