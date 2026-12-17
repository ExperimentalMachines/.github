# Experimental Machines

Independent measurements of AI hardware, small models trained in the open, and tools to run open weights on a phone. We publish the measurements, methods, and raw results behind our claims.

## Two sites

| Site | Focus |
|---|---|
| [experimentalmachines.org](https://experimentalmachines.org) | AI accelerator benchmarks from datacenter to phone scale, and the [research posts](https://experimentalmachines.org/research/) behind them. Source: [experimentalmachines.org](https://github.com/ExperimentalMachines/experimentalmachines.org). |
| [experimentalintelligence.org](https://experimentalintelligence.org) | Small models trained from scratch, with weights, code, and training logs. Source: [experimentalintelligence.org](https://github.com/ExperimentalMachines/experimentalintelligence.org). |

## On the phone

| Project | What it is |
|---|---|
| [OpenWeights](https://github.com/ExperimentalMachines/openweights) | An Android app for open-weight language models. It searches Hugging Face in the app, estimates whether a model fits before download, and runs locally without an account, cloud service, or telemetry, through llama.cpp (GGUF) and ExecuTorch (`.pte`). On [Google Play](https://play.google.com/store/apps/details?id=io.github.alpharomercoma.openweights) under Apache 2.0. An experimental [iOS counterpart](https://github.com/ExperimentalMachines/OpenWeights-iOS) is in development. |
| [ExecuServe](https://github.com/ExperimentalMachines/execuserve) | Keeps compiled ExecuTorch models loaded on an Android phone and answers the OpenAI and Anthropic APIs over HTTP, for other apps on the phone or on your network. On [Google Play](https://play.google.com/store/apps/details?id=org.experimentalmachines.execuserve). [execuserve-client](https://github.com/ExperimentalMachines/execuserve-client) is the Android library other apps use to call it. |
| [ExecuPack](https://github.com/ExperimentalMachines/execupack) | Compiles supported open-weight models on GitHub-hosted runners for phone CPUs (XNNPACK), GPUs (Vulkan), and Qualcomm and MediaTek NPUs, smoke-tests each `.pte` with the app's runner, and publishes them to Hugging Face. The [export matrix](https://experimentalmachines.org/executorch/) lists every published build. |
| [Mobile Agent](https://github.com/ExperimentalMachines/mobile-agent) | Runs the LFM3 Mobile Agent on the phone's GPU with LiteRT-LM, with the conversion recipe, parity checks, and a minimal Android app. |

[experiments](https://github.com/ExperimentalMachines/experiments) holds the measurements behind OpenWeights, ExecuPack, and ExecuServe: the device harness, every run file, and the write-ups. [ExecuBench](https://github.com/ExperimentalMachines/execubench) will benchmark compiled models on real phones in AWS Device Farm; it is in planning, with no results yet.

## Recent research

Each post on [experimentalmachines.org/research](https://experimentalmachines.org/research/) links its raw results.

- [Rounding a model to 4 bits: RTN, GPTQ and AWQ](https://experimentalmachines.org/research/rtn-gptq-awq/), on three models (November 2026)
- [Shrinking the KV cache on a phone](https://experimentalmachines.org/research/kv-cache/): an 8-bit cache on the CPU and a 16-bit mode on the GPU against 32-bit (November 2026)
- [Prefill and decode on Dimensity 9300+ and Snapdragon 8 Gen 3](https://experimentalmachines.org/research/dimensity-9300-snapdragon-8-gen-3/) (November 2026)
- [Why CPU decode stalls when a phone throttles](https://experimentalmachines.org/research/decode-stall/) (November 2026)
- [Prefill and decode on CPU, GPU and NPU](https://experimentalmachines.org/research/prefill-decode/), eight models on a Snapdragon 8 Elite Gen 5 (November 2026)

Earlier posts cover [latency on five chips](https://experimentalmachines.org/research/latency/), [the exported window](https://experimentalmachines.org/research/window/), [reruns](https://experimentalmachines.org/research/reruns/), and datacenter hardware (MI300X against H200, AWS Trainium and Inferentia, one RTX 4090 serving coding agents).

## Talks

| Event | Talk |
|---|---|
| PyTorch Day Japan, Tokyo, 10 December 2026 | When the KV Cache Cannot Roll Back: Prefix Reuse on Android |
| PyTorch Day Korea, Seoul, 21 November 2026 | The Search It Never Made: When a 1.2B On-Device Model Should Call Web Search |
| GitHub Universe, San Francisco, 28 October 2026 | When is local Copilot worth it? |
| PyTorch Conference Europe, Paris, 8 April 2026 | De-mystifying PyTorch for ASICs |

Findings and links: [experimentalmachines.org/conferences](https://experimentalmachines.org/conferences/).

## Models on Hugging Face

The [Experimental Machines Hugging Face organization](https://huggingface.co/experimentalmachines) has 63 public model repositories and 9 public datasets. Collections are the model navigation surface.

| Collection | Contents |
|---|---|
| [LFM2.5 for ExecuTorch](https://huggingface.co/collections/experimentalmachines/lfm25-for-executorch-6aad16d614c3540ca70fc977) | LFM2.5 1.2B and 2.6B ExecuTorch exports. |
| [LFM2.5 Abliterated for ExecuTorch](https://huggingface.co/collections/experimentalmachines/lfm25-abliterated-for-executorch-6aad2156b906a298950899cb) | The 1.2B and 2.6B heretic exports, with 2k through 32k windows. |
| [Qwen3 for ExecuTorch](https://huggingface.co/collections/experimentalmachines/qwen3-for-executorch-6aadea320b7db407b2124bad) | Qwen3 deployment exports. |
| [Qwen2.5 for ExecuTorch](https://huggingface.co/collections/experimentalmachines/qwen25-for-executorch-6aadea30b6dc6303fe2d606b) | Qwen2.5 deployment exports, including Qwen2.5-Math 1.5B. |
| [Llama 3.2 for ExecuTorch](https://huggingface.co/collections/experimentalmachines/llama-32-for-executorch-6aad16db65a6e6b677b18e49) | Llama 3.2 deployment exports. |
| [SmolLM2 for ExecuTorch](https://huggingface.co/collections/experimentalmachines/smollm2-for-executorch-6aad16dcc1832da6f696a90d) | SmolLM2 deployment exports. |
| [QwenGrad for ExecuTorch](https://huggingface.co/collections/experimentalmachines/qwengrad-for-executorch-6aa5008c9414ee393594e3a8) | The evaluated ExecuTorch deployment build for the OpenGrad study. |
| [LFM3 Mobile Agent](https://huggingface.co/collections/experimentalmachines/lfm3-mobile-agent-6b03a79f8e23b8dde16e8326) | Screenshot-only Android agents from LFM3-VL-2B: the recommended model, an evaluated alternative, development models and comparison fine-tunes, their phone formats, and the training datasets. |

The newer ExecuTorch exports (LFM3 1.7B and 1.7B Base, Gemma 3 1B, Phi-4-mini, Qwen3-4B-Thinking-2507) are not yet in a collection; the [export matrix](https://experimentalmachines.org/executorch/) lists them.

Each export card identifies the source revision, quantization recipe, context window, file checksum, and smoke-test result. The compiled LFM2.5 exports use the fixed prompt-state recipe and GPTQ-solved int4 weights; benchmark reports distinguish model behavior from export validation.

`QwenGrad-DPO` is intentionally outside the collections because it is the standard Transformers-format research checkpoint from the [OpenGrad](https://github.com/arjhinety/OpenGrad) study, rather than an app deployment artifact. Its paired ExecuTorch program is in the QwenGrad collection.

## LFM3 Mobile Agent

[LFM3 Mobile Agent](https://github.com/ExperimentalMachines/lfm3-mobile-agent) post-trains LiquidAI's LFM3-VL-2B into a small, screenshot-only Android agent that runs on the phone. [`LFM3-VL-2B-MobileAgent`](https://huggingface.co/experimentalmachines/LFM3-VL-2B-MobileAgent) is the recommended model. On three held-out AndroidWorld seeds it solved 54 of 348 tasks against GUI-Owl-1.5-2B's 47: non-inferior under a preregistered margin, superiority not shown, and GUI-Owl is clearly better on MobileWorld. `-Counterfactual` is an evaluated alternative, not a recommendation over it; `-Dev-<Recipe>` repositories are development models kept so results can be reproduced. Every model has a 4-bit `-GGUF` repository for llama.cpp. The [naming guide](https://github.com/ExperimentalMachines/lfm3-mobile-agent/blob/main/docs/naming.md) maps the current names to the earlier version labels (v1 to v4.6). The repository holds the training code, data builders, benchmark harnesses, raw results, preregistrations, and audits.

[`LFM3-VL-2B-MobileAgent-LiteRT`](https://huggingface.co/experimentalmachines/LFM3-VL-2B-MobileAgent-LiteRT) is one int8 file for the phone's GPU that picks the same action as the original model on 90.6% of 180 test steps, at about 3.5 s per model call on a Snapdragon reference phone. In first tests on the phone the [Mobile Agent](https://github.com/ExperimentalMachines/mobile-agent) app completed 3 of 11 everyday tasks.

## Evaluation tools and studies

- [capri](https://github.com/ExperimentalMachines/capri) checks whether a quantized or exported model still decides to call its tools when it should, and not when it shouldn't, running the same labelled cases through Transformers, llama.cpp, ExecuTorch, and a phone's own engines. [capri-rs](https://github.com/ExperimentalMachines/capri-rs) is its Rust port.
- [tool-choice-contrast](https://github.com/ExperimentalMachines/tool-choice-contrast) is a frozen evaluation corpus that holds the question fixed and varies only the offered tools, so the correct decision changes while the question does not.
- [WeightSpaceAbliteration](https://github.com/ExperimentalMachines/WeightSpaceAbliteration) is a pre-registered study of whether a weight-space edit removes the refusal direction from an instruction-tuned model, with the split, judges, endpoints, and margin fixed and hashed before any result.
- [OpenGrad](https://github.com/arjhinety/OpenGrad) is a controlled post-training study of small open-weight models, with pre-registered evaluation gates, per-example records, negative findings, weights, code, and training logs. The frozen evidence is tagged [`study-001`](https://github.com/arjhinety/OpenGrad/tree/study-001), with reports at [opengrad.arjhinety.com](https://opengrad.arjhinety.com/studies/001).

## Contact

alpha@experimentalmachines.org · arjhine@experimentalmachines.org
