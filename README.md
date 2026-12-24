# KDX Resolution

**The right width × height for every model in ComfyUI.** Pick a native size from a list, or turn an aspect ratio (typed,
from a prompt or from an LLM answer) into a size the model was made for.

![Preset Picker to Empty Latent Image](docs/images/preset-picker.webp)

[Install](#install) · [First use](#first-use) · [Features](#features) · [Which node do I need?](#which-node-do-i-need) ·
[Documentation](#documentation)

## Install

**ComfyUI-Manager:** search for **KDX Resolution** and install it.

**Manual:**

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/korodexios/ComfyUI-KDX-Resolution.git
# restart ComfyUI
```

Update: `git pull` in that folder, restart ComfyUI, reload the browser tab (Ctrl+F5).
Standard library only: no `pip install`, Python 3.10+.

## First use

1. Add **📑 Preset Picker** (menu **KDX/Resolution**).
2. Choose your `model`, then a `preset` from that model's own list.
3. Connect `width` and `height` to Empty Latent Image and press **Run**.

To see the size before you run anything: right-click the node > **Show info in the node**. More:
[Quick start](docs/01-quick-start.md).

## Features

### It tells you what you get, and why

Every node has a **result box**: the size, its real ratio and megapixels, and which rule was used. It updates while you
edit. It is off by default; right-click a node, or *Settings > KDX* for all of them.

### From an aspect ratio to a size

Text or JSON in, pixels out. Here an LLM answer says `21:9`; Flux has no such native size, so AutoRes Core computes one
on Flux's own grid and reports it.

![AR Extractor to AutoRes Core to latent](docs/images/ar-to-size.webp)

### Bigger without breaking the ratio

**📶 Resolution Step** walks up and down sizes of the same ratio; **📏 Resolution Scaler** gives the size for a hires-fix pass.

![Megapixel Selector, Resolution Step and Resolution Scaler](docs/images/steps-and-scale.webp)

### What else it does well

- **28 model profiles** (Qwen-Image, Flux, Flux-2, FLUX 3 Klein, Krea 2, MiniMax H3, SDXL, SD 1.5 / 3.5, Z-Image,
  Wan 2.2, LTX, HunyuanVideo, MOVA, Mochi, CogVideoX, SVD, AnimateDiff …) with native sizes, grid and limits, most
  checked against the makers' official tables. [All profiles](docs/03-model-profiles.md)
- **Your own models:** a small editor for your own size table; it appears in every model dropdown as `★ <name>`.
- **Exact-ratio solver:** computed sizes keep the exact ratio whenever the grid allows it.
- **Reads ratios from anything:** JSON, plain text, `--ar 16:9`.
- **Plain numbers and text** in and out, so it fits into any workflow.

## Which node do I need?

| I want to… | Node |
|---|---|
| choose a size from the model's official list | 📑 Preset Picker |
| aspect ratio (+ optional megapixels) → W×H for a model | 🎯 AutoRes Core |
| W×H for a ratio and megapixels, no model | 🧮 Megapixel Selector |
| ratio from an LLM JSON answer, text or `--ar 16:9` | 🔎 AR Extractor / 🧾 Prompt Extractor |
| try a prompt in several ratios | 🎲 AR Batch Tester |
| check, label or snap a size | ✅ AR Validator, ↔️ Reverse AR Matcher, 🧲 Nearest Native Preset |
| bigger / smaller with the same ratio, hires-fix size | 📶 Resolution Step, 📏 Resolution Scaler |
| W×H as text | 🔗 Resolution → String |

<details>
<summary><b>See all 12 nodes</b></summary>

![All twelve nodes](docs/images/nodes.webp)
</details>

## Example workflows

In ComfyUI: **Templates → ComfyUI-KDX-Resolution**, or the files in [`example_workflows/`](example_workflows). They need
no model. [What each one shows](docs/05-example-workflows.md)

| Workflow | Shows |
|---|---|
| **1 preset picker to latent** | the simplest way to a native size: start here |
| **2 LLM JSON aspect ratio to latent** | a ratio from JSON becomes a size |
| **3 megapixels, size steps and hires scale** | bigger sizes with the same ratio |
| **4 test several aspect ratios** | a new ratio on every run |

## Works with the other KDX packs

```mermaid
flowchart LR
  A["🎛️ Wildcard Studio<br>writes the prompt"] --> B["💬 KDX LLM<br>improves it (optional)"]
  B --> C["🎯 KDX Resolution<br>picks the size"]
  C --> D["Your sampler"]
```

Each pack works alone: [KDX Wildcard Studio](https://github.com/korodexios/ComfyUI-KDX-Wildcard-Studio) ·
[KDX LLM](https://github.com/korodexios/ComfyUI-KDX-LLM). How to wire them:
[With the other KDX packs](docs/04-kdx-packs.md).

## Documentation

| | |
|---|---|
| [Quick start](docs/01-quick-start.md) | install, first size, the result box |
| [Nodes](docs/02-nodes.md) | every node: inputs, outputs, examples |
| [Model profiles and presets](docs/03-model-profiles.md) | all profiles, your own preset lists, hiding models |
| [With KDX Wildcard Studio and KDX LLM](docs/04-kdx-packs.md) | aspect ratio from JSON, Prompt Extractor |
| [Example workflows](docs/05-example-workflows.md) | the four workflows in `example_workflows/` |
| [Development](docs/06-development.md) | tests, code layout, rules for changes |

## License

MIT — see [LICENSE](LICENSE).
