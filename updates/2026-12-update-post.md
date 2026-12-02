# Local LLM coding on workstation GPUs: what we measured (December 2026 update)

*Draft for review. Individual-model results only. Data and per-run notes: this repository.*

Over the past two weeks we ran about forty configurations of open-weight coding models on one workstation, to find out what actually works for writing software locally. Everything below is a single model run on its own.

## How we tested
- **Machine:** Dell T7920, two NVIDIA RTX PRO 6000 Blackwell Max-Q cards (96 GB each), 512 GB of DDR4 system RAM.
- **Benchmark:** Aider Polyglot, 225 exercises in six languages (C++, Go, Java, JavaScript, Python, Rust), edit format diff. The standard score allows two tries per exercise; the model sees the failing test output after the first try.
- **Engines:** Basalt, Strata, Maya, vLLM, SGLang, llama.cpp. Same harness and same exercises for every run.
- **Also measured:** speed (one request and several at once), prompt-reading speed, memory, and a separate test in which a model reviews code that contains planted defects.

## Results at a glance (two tries, one run each)
| Model | Engine / layout | Thinking | Passed within two tries | Median time per exercise |
|---|---|---|---|---|
| Qwen3.8-Flash-Next Q8 | Strata, one card + RAM | on | 85.8% | 2.5 min |
| DeepSeek V4.1-Flash (2-bit) | Maya, one card + RAM | on | 85.8% | 8.8 min |
| Qwen3.5-397B Q4_K_M | llama.cpp, two cards + RAM | off | 84.4% | 6.2 min |
| Qwen3.8-27B BF16 | vLLM, one card | on | 75.1% | 7.3 min |
| Qwen3.8-Flash-Next Q8 | Strata, one card + RAM | off | 74.2% | 0.2 min |
| Qwen3.8-Flash-Next 2-bit | Maya, one card | off | 73.3% | 1.0 min |
| Qwen3.8-Flash-Next NVFP4 (4-bit) | vLLM, two cards | off | 72.9% | 0.3 min |
| Qwen3.8-Flash-Next NVFP4 (4-bit) | SGLang, one card | off | 72.9% | 27.5 s |
| Qwen3.8-Flash-Next Q8 | Basalt, one card + RAM | off | 72.0% | 0.2 min |
| Qwen3.8-27B NVFP4 | vLLM, one card | on | 71.1% | 3.3 min |
| Qwen3.8-27B FP8 | vLLM, one card | on | 69.3% | 4.0 min |
| DeepSeek V4.1-Flash (2-bit) | Maya, two cards | off | 69.3% | 0.6 min |
| DeepSeek V4.1-Flash (2-bit) | Maya, one card + RAM | off | 68.0% | 1.7 min |
| DeepSeek V4.1-Flash (2-bit) | Basalt, two cards | off | 66.2% | 30 s |
| Qwen3-235B-A22B NVFP4 | vLLM, two cards | off | 53.8% | 0.7 min |
| gpt-oss-120b | vLLM, one card | off | 53.3% | 0.7 min |
| Qwen3.8-27B-Turbo (community fine-tune) BF16 | vLLM, one card | off | 52.4% | 57 s |
| Qwen3.8-27B FP8 | vLLM, one card | off | 50.7% | 0.8 min |
| Qwen3.8-27B BF16 | vLLM, one card | off | 50.2% | 1.3 min |
| Laguna S 2.1 FP8 | vLLM, two cards | off | 46.7% | 0.3 min |
| Qwen3.8-27B NVFP4 | vLLM, one card | off | 42.7% | 0.5 min |
| Mistral Small 4 119B NVFP4 | vLLM, one card | off | 15.1% | 0.2 min |
| Devstral Small 2 24B | vLLM, one card | off | 13.8% | 0.4 min |

Full table with first-try scores, per-language results and run settings is in this repository.

## What we observed
1. **Thinking mode buys accuracy and costs time, by a lot.** Turning thinking on lifted every model we tried by 12 to 28 points on the two-try score, and multiplied the median time per exercise by roughly 5 to 12 times. Flash-Next went from 74% to 86% (median 0.2 to 2.5 minutes), DeepSeek from 68% to 86% (1.7 to 8.8 minutes), Qwen3.8-27B FP8 from 51% to 69% (0.8 to 4.0 minutes). If time to a working answer matters, a fast model without thinking often wins on the clock.
2. **Giving a single model more tries with test feedback closes most of the gap.** In separate runs with up to ten tries, the same models solved 89 to 92% of exercises: Flash-Next Q8 about 91%, DeepSeek 2-bit 92%, Flash-Next NVFP4 89%. Qwen3.8-27B FP8 reached 84%. Those numbers are not comparable with two-try leaderboard scores.
3. **Four-bit weights are not a free lunch, but they are not a penalty everywhere.** Qwen3.8-27B lost about 8 points at 4-bit (NVFP4) against 8-bit with thinking off, but not with thinking on. Flash-Next NVFP4 scored the same as its 8-bit build (72.9% vs about 72%). The two-bit Flash-Next build held up well (73.3% against about 72-74% for the 8-bit build). Test each model; do not assume.
4. **The engine matters less than the model, but speed matters.** The same Flash-Next Q8 model scored 72.0% on Basalt and 74.2% on Strata, within the run-to-run spread. The engines differ in speed and in how many requests they serve at once.
5. **One request versus many requests are different problems.**

| One card, Flash-Next | Basalt Q8 | SGLang NVFP4 |
|---|---|---|
| One request, 1K prompt | 185 tok/s | 93 tok/s |
| Four requests together, total output | about 150 tok/s | about 298 tok/s |
| Eight requests together, total output | about 150-172 tok/s | about 435 tok/s |
| Context per request | 65,536 | 131,072 |

   For one job at a time, the 8-bit build on Basalt decodes about twice as fast. When several sessions share a card, the 4-bit build on SGLang produced far more total output, with twice the context per request. Basalt's parallel slots did not raise total output (about 150-170 tok/s however many slots) and its accuracy dropped to 71.1% with four requests at once.
6. **Big does not mean good at code.** Qwen3-235B and gpt-oss-120b scored 53-54%; Mistral Small 4 119B and Devstral Small 2 scored 14-15%. Vendor numbers for these models did not match what we measured. Qwen3.5-397B reached 84% but took 6 minutes per exercise and 13 hours for the run.
7. **Reviewing code is a different skill from writing it.** In our planted-defect test (known bugs plus clean controls), DeepSeek V4.1-Flash caught 5 of 6 on two cards and 7 of 12 on one card plus RAM on the strict count; Qwen3.8-Flash-Next caught 5 of 12 (Q8) and 6 of 12 (NVFP4). A model that scores well at writing code was not automatically the better reviewer. These are small samples.
8. **Community fine-tunes need checking, not trusting.** A community fine-tune of Qwen3.8-27B (BF16) scored 52.4% with thinking off, about two points above the stock model, within what one run can show. With thinking on it could not finish the standard run inside our 20-hour limit, and it once generated without end. Its training data is unverified, so we treat it as a data point only.
9. **Memory headroom decides what is practical.** On one 96 GB card, the NVFP4 Flash-Next build fit everything but its embedding table (kept in system RAM), left 3 GB free on the GPU, and held a 564,096-token cache pool. Prompt reading ran at about 3,200 to 5,200 tokens per second; 8-bit Basalt read 800 to 4,100.

## Caveats
- One run per configuration unless stated. Run-to-run spread on the same configuration was several points on the two-try score, so differences of a few points are noise.
- Aider Polyglot is public; some training overlap is possible. Our numbers are not comparable with leaderboard figures that use different settings.
- Quantised builds are community exports; their licences follow the original models and we have not reviewed every one.
- Speed numbers are from this machine, these engine versions, these prompts.

## Data
Every run, the settings, per-language results and timing are in this repository. We will keep adding runs as we test more models and hardware.
