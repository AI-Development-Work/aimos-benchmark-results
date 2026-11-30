# Inference engines: what we tested

Our benchmark results (see [README.md](README.md)) kept pointing at the same thing: on local hardware, **the engine matters as much as the model**. The same 2-bit DeepSeek build solved 88% of exercises within 5 minutes on one engine setup and 79% on another, and the same 397B model ran at 18 tok/s with part of it in system RAM. This page compares the engines we use or are evaluating.

## The engines

| Engine | What it is | Models | Where it shines | Where it falls short for us |
|---|---|---|---|---|
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | The general-purpose GGUF engine; CPU+GPU, every quant format | Almost all | Runs anything; MoE expert offload (`--n-cpu-moe`) lets models larger than VRAM run at all | Offloads whole layers' experts, not the hot ones; slow when experts live in RAM (Qwen3.5-397B: ~18 tok/s, GPUs ~10% busy) |
| [vLLM](https://github.com/vllm-project/vllm) | High-throughput production server | Most HF checkpoints; FP8/NVFP4 on Blackwell | Fastest when the whole model fits in VRAM; batching, prefix caching | Needs the model fully in VRAM; new architectures need dedicated images (Qwen3.8-Flash-Next: `vllm/vllm-openai:qwen38-flash-next`) |
| [SGLang](https://github.com/sgl-project/sglang) | High-throughput server, strong on structured/agentic workloads | Most HF checkpoints | Day-0 support for new models | Same VRAM constraint as vLLM (not yet benchmarked here) |
| [Project Maya](https://github.com/mw00/project-maya) | Engine for very large MoE models on a few GPUs | DeepSeek, GLM, MiniMax, Qwen3.8-Flash-Next | Expert placement by available VRAM; fair scheduling across parallel requests; per-request context | Ran our 2-bit DeepSeek fully on 2 GPUs at ~72 tok/s — the best time-to-solution result so far |
| [Strata](https://github.com/Niko1221/Strata) | Single-model engine for Qwen3.8-Flash-Next, built on llama.cpp/ggml | Qwen3.8-Flash-Next only | Hot experts in VRAM, cold in RAM/SSD, CPU computes missing experts in parallel; MTP speculative decoding; one-click install | One model; tuned for 12–24 GB consumer GPUs |
| [Basalt](https://github.com/jesdga95/basalt) | Strata fork tuned for NVIDIA Blackwell | Qwen3.8-Flash-Next only | Blackwell (sm_120) kernels, second GPU as a peer expert tier, single-file `.basalt` packs; author reports 2.6× Strata on a 5090 + 5060 Ti | One model; context shared across parallel slots; one developer, early |

## What we learned

1. **Fit in VRAM beats everything.** Fully GPU-resident runs were 4–12× faster than RAM-offloaded ones on the same machine.
2. **Big MoE models tolerate aggressive quantization; small dense models don't.** 2-bit DeepSeek still scored 69%; Qwen3.8-27B lost 8 points from 8-bit to 4-bit.
3. **Time to a correct solution favors fast models that retry over slow "thinking" models.** DeepSeek with thinking off and test feedback solved 88% within 5 minutes; with thinking on, 30%.
4. **Malformed edits are a hidden cost.** One run lost a large share of its score to 62 broken responses, not wrong answers.

First same-model result: Qwen3.8-Flash-Next Q8_0 retry run: Basalt 90.7% in 2h40m vs Strata 89.8% in 3h24m (see RESULTS.md).
