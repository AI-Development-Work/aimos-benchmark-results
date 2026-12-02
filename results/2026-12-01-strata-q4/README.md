# Strata 0.1.70, Qwen3.8-Flash-Next UD-Q4_K_XL (1-2 Dec 2026)

Single-model speed and memory test. Status: **phase 1 (no MTP) complete; MTP phase running**, to be added.

Setup: Dell T7920, 2x RTX PRO 6000 Blackwell Max-Q 96 GB, 512 GB DDR4. Context 262144, 4 parallel slots, int8 KV, vision off.

| Test | Result |
|---|---|
| Ready after | ~390 s; GPU0 96,706 / 97,887 MiB, GPU1 94,178 / 97,887 MiB; no OOM |
| Single request, 1K prompt | 144.0 tok/s decode, 2,747 prompt tok/s |
| Single request, 16K prompt | 138.9 tok/s decode, 6,500 prompt tok/s |
| 4 concurrent | ~271 tok/s total |
| 8 concurrent (4 slots, rest queue) | ~212 tok/s over wall-clock, 8/8 ok |
| Prompt reading 4K / 32K / 128K / 250K | 4,874 / 6,504 / 5,976 / 5,277 tok/s |

Spreadsheet: `strata-q4-phase1-results.xlsx`. One run; treat differences of a few percent as noise.
