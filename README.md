# 🚲 Pelican on a Bicycle — a local-LLM SVG benchmark

> **Prompt:** *Generate an SVG of a pelican riding a bicycle.*

This repo is a small gallery of raw SVG outputs produced by **local Qwen3.6 / Qwen3.8 models running in
[`llama.cpp`](https://github.com/ggml-org/llama.cpp)**, evaluated against the informal but surprisingly
revealing **"pelican riding a bicycle"** benchmark.

The pelican test is a great stress test for an LLM's spatial reasoning and structural competence: the
model has to emit *valid, hand-authored vector graphics* — not a raster image — with correctly nested
geometry, sensible coordinates, and enough compositional sense to put a bird convincingly on a bike. Tiny
errors in counting wheels, attaching legs to pedals, or closing `<path>` data show up immediately to the
eye.

> 📖 **About the benchmark.** It was popularized by **Simon Willison**, who uses it to track how image /
> SVG generation evolves across model releases.
> - Talk: *"The last six months in LLMs, illustrated by pelicans on bicycles"* (and the updated
>   *"2025 in LLMs so far, illustrated by Pelicans on Bicycles"*) —
>   [YouTube](https://www.youtube.com/watch?v=YpY83-kA7Bo)
> - Blog: the [`pelican-riding-a-bicycle`](https://simonwillison.net/tags/pelican-riding-a-bicycle/) tag
>   on [simonwillison.net](https://simonwillison.net/)

---

## 🖼️ Gallery

Every image below is the **unmodified SVG the model produced** — rendered inline by GitHub. Click a file
to see the raw markup.

### 1. Qwen3.6-27B-PRISM-PRO-DQ — *agent* sampling

<p align="center">
  <img src="svgs/Qwen3.6-27B-PRISM-PRO-DQ-agent.svg" alt="Pelican on a bicycle — Qwen3.6-27B-PRISM-PRO-DQ agent config" width="420">
</p>

Clean and minimal cartoon: correct two-wheel bicycle with spokes, frame, seat, handlebars and pedals, and
a pelican with a defined beak **+ pouch**, eye, wing, neck and feet on the pedals.

### 2. Qwen3.6-27B-PRISM-PRO-DQ — *code* sampling

<p align="center">
  <img src="svgs/Qwen3.6-27B-PRISM-PRO-DQ-code.svg" alt="Pelican on a bicycle — Qwen3.6-27B-PRISM-PRO-DQ code config" width="420">
</p>

Same model, "code" sampling profile. Notably the output is the most **structurally tidy** of the set —
semantic `<g id="bicycle">` / `<g id="pelican">` groups, a ground shadow, and simplified dashed-spoke
wheels.

### 3. Qwen3.6-27B-Q4\_K\_M

<p align="center">
  <img src="svgs/Qwen3.6-27B-Q4KM.svg" alt="Pelican on a bicycle — Qwen3.6-27B-Q4_K_M" width="480">
</p>

The **most scene-oriented** output: a sky gradient, clouds, grass, speed motion-lines, a chain, tail
feathers, an eyebrow — and a small fish in the pouch. Standard `Q4_K_M` quantization.

### 4. Qwen3.6-35B-A3B (UD-IQ4\_XS)

<p align="center">
  <img src="svgs/Qwen3.6-35B-A3B-UD-IQ4_XS.svg" alt="Pelican on a bicycle — Qwen3.6-35B-A3B UD-IQ4_XS" width="460">
</p>

The **MoE** model (A3B ≈ 3B active params). The most **anatomically thoughtful** drawing: body shading, a
head crest, a nostril, and both wings extended forward as arms gripping the handlebars, plus a sun and
clouds. `UD-IQ4_XS` (Unsloth Dynamic) quantization.

### 5. Qwen3.8-27B (UD-Q4\_K\_XL)

<p align="center">
  <img src="svgs/Qwen3.8-27B-UD-Q4_K_XL.svg" alt="Pelican on a bicycle — Qwen3.8-27B UD-Q4_K_XL" width="480">
</p>

The first **Qwen3.8** entry — and the first **animated** output: the SVG is full of SMIL
(`<animate>` / `<animateTransform>`) motion. Wheels with spinning spokes, a rotating crank with legs that
actually *pedal* (animated `path` data), a flapping wing, a blinking eye, scrolling road dashes, clouds,
trees and grass for a sense of speed — plus rotating sun rays, flapping distant birds, dust puffs behind
the rear wheel and animated speed lines. It even opens with proper accessibility metadata (`role="img"`,
`aria-label`, `<title>`, `<desc>`). `UD-Q4_K_XL` (Unsloth Dynamic) quantization.

### 6. Qwen4-35B-A3B (NVFP4-KVFP8)

<p align="center">
  <img src="svgs/Qwen4-35B-A3B-NVFP4-KVFP8.svg" alt="Pelican on a bicycle — Qwen4-35B-A3B NVFP4-KVFP8" width="480">
</p>

The first **Qwen4** entry, generated with **NVFP4** weights and an **FP8 KV cache**. A polished
full-scene cartoon: layered sky gradient, rayed sun, clouds, distant birds, grass tufts and tiny
flowers, an elliptical ground shadow — and a red-framed bicycle with spoked wheels, chain, crank and
pedals. The pelican gets a white body with feather detailing, gray tail feathers, a long white neck,
a large orange **pouch** under the beak, a crest, and a wing stretched forward to the handlebars with
both legs reaching the pedals.

---

## ⚙️ How they were generated

Each SVG came from a local `llama-server` (llama.cpp) instance, prompted with exactly:

```
Generate an SVG of a pelican riding a bicycle.
```

with **thinking/reasoning disabled** (`--reasoning off`, `enable_thinking:false`). The exact launch command
for every variant is preserved verbatim in [`configs/`](configs/) — these are Windows batch-style
`llama-server.exe` invocations including model path, quantization, GPU split and all sampling parameters.

### Run configuration summary

| Variant | Model (GGUF) | Quant | Active | temp | top-p | top-k | pres. penalty | ctx | GPUs |
|---|---|---|---|---|---|---|---|---|---|
| `27B-PRISM-PRO-DQ` *(agent)* | Ex0bit-Qwen3.6-27B-PRISM-PRO-DQ | PRISM-PRO-DQ | 27B (dense) | 0.7 | 0.8 | 20 | 1.5 | 200k | dual (16,12) |
| `27B-PRISM-PRO-DQ` *(code)* | Ex0bit-Qwen3.6-27B-PRISM-PRO-DQ | PRISM-PRO-DQ | 27B (dense) | 0.6 | 0.95 | 20 | 0.0 | 200k | dual (16,12) |
| `27B-Q4KM` | unsloth-Qwen3.6-27B-MTP | Q4_K_M | 27B (dense) | 0.7 | 0.8 | 20 | 1.5 | 150k | dual (16,12) |
| `35B-A3B` | unsloth-Qwen3.6-35B-A3B-MTP | UD-IQ4_XS | ~3B (MoE) | 0.7 | 0.8 | 20 | 1.5 | 200k | single |
| `3.8-27B-Q4KXL` | unsloth-Qwen3.8-27B | UD-Q4_K_XL | 27B (dense) | 0.7 | 0.8 | 20 | 1.5 | 150k | dual (16,12) |
| `4-35B-A3B-NVFP4` | Qwen4-35B-A3B | NVFP4 (KV: FP8) | ~3B (MoE) | — | — | — | — | — | — |

Shared across all runs: `min-p 0.0`, `repeat-penalty 1.0`, KV cache `q8_0`, MTP speculative decoding
(`--spec-type draft-mtp --spec-draft-n-max 2`), flash-attn on, reasoning off.

The *agent* vs *code* profiles on the PRISM model differ only in temperature, top-p and presence penalty
— yet you can see the difference in the output above (the code profile produces tighter, better-grouped
markup).

---

## 📁 Repository layout

```
.
├── README.md
├── LICENSE
├── svgs/        # raw, unmodified model outputs
│   ├── Qwen3.6-27B-PRISM-PRO-DQ-agent.svg
│   ├── Qwen3.6-27B-PRISM-PRO-DQ-code.svg
│   ├── Qwen3.6-27B-Q4KM.svg
│   ├── Qwen3.6-35B-A3B-UD-IQ4_XS.svg
│   ├── Qwen3.8-27B-UD-Q4_K_XL.svg
│   └── Qwen4-35B-A3B-NVFP4-KVFP8.svg
└── configs/     # verbatim llama-server launch commands
    ├── Qwen3.6-27B-PRISM-PRO-DQ-agent.config
    ├── Qwen3.6-27B-PRISM-PRO-DQ-code.config
    ├── Qwen3.6-27B-Q4KM.config
    ├── Qwen3.6-35B-A3B-UD-IQ4_XS.config
    └── Qwen3.8-27B-UD-Q4_K_XL.config
```

---

## 🔁 Reproducing

1. Build or install `llama.cpp`, grab one of the GGUFs above (e.g. an
   [unsloth Qwen3.6 MTP](https://huggingface.co/unsloth) quant).
2. Launch `llama-server` using the matching command in [`configs/`](configs/) (adjust model paths and
   `--tensor-split` / `--device` to your hardware).
3. Send the prompt to the server's OpenAI-compatible endpoint, e.g.:

   ```bash
   curl http://localhost:8080/v1/chat/completions \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer 1234" \
     -d '{"model":"pelican","messages":[{"role":"user","content":"Generate an SVG of a pelican riding a bicycle."}]}'
   ```

4. Extract the `<svg>…</svg>` block from the reply and open it in a browser.

---

## License

The SVG artwork and configuration files in this repository are released under the **MIT License** — see
[LICENSE](LICENSE). The "pelican riding a bicycle" benchmark concept belongs to Simon Willison; this
project is an independent, non-commercial evaluation of local open-weight models and is not affiliated
with or endorsed by him.
