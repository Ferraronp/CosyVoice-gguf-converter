# CosyVoice GGUF Converter

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ferraronp/CosyVoice-gguf-converter/blob/main/CosyVoice_to_gguf.ipynb)

Convert [FunAudioLLM/Fun-CosyVoice3-0.5B-2512](https://huggingface.co/FunAudioLLM/Fun-CosyVoice3-0.5B-2512) to GGUF format for inference with [llama.cpp](https://github.com/ggerganov/llama.cpp) / [llama-cpp-python](https://github.com/abetlen/llama-cpp-python).

Pre-converted quantized models are available on Hugging Face: [Ferraronp/CosyVoice3-qwen2.5-0.5b-speech-gguf](https://huggingface.co/Ferraronp/CosyVoice3-qwen2.5-0.5b-speech-gguf)

## What it does

CosyVoice3's LLM component is a Qwen2.5-0.5B model with an extended vocabulary — text tokens plus speech tokens. The standard HuggingFace checkpoint stores these as separate weights (`embed_tokens`, `speech_embedding`, `llm_decoder`) inside a `.pt` file.

This notebook:
1. Downloads the CosyVoice3 checkpoint and the Qwen2.5-0.5B tokenizer
2. Merges text and speech embeddings into a single weight matrix
3. Patches `config.json` and `vocab.json` accordingly
4. Exports a `.safetensors` file compatible with `convert_hf_to_gguf.py`
5. Converts to GGUF and quantizes to all common quant types

## Important

The output model predicts **speech tokens**, not audio. It must be used as part of a full CosyVoice pipeline — the GGUF file alone produces no sound.

## Usage

Open the notebook in Colab via the badge above. A T4 GPU is sufficient.

The notebook will produce:
- `cosyvoice_llm_f32.gguf` / `f16.gguf` / `bf16.gguf` — base conversions
- `quants/cosyvoice_llm_<QTYPE>.gguf` — all quant types (Q2_K through Q8_0)

## Available quants

| Type | Size |
|------|------|
| Q2_K | ~425 MB |
| Q3_K_S / M / L | ~425–456 MB |
| Q4_0 / Q4_1 | ~439–470 MB |
| Q4_K_S / M | ~490–502 MB |
| Q5_0 / Q5_1 | ~501–532 MB |
| Q5_K_S / M | ~526–533 MB |
| Q6_K | ~663 MB |
| Q8_0 | ~689 MB |
| F16 / BF16 | ~1.29 GB |
| F32 | ~2.58 GB |

## License

Apache 2.0
