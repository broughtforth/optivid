# Optivid 🎬✨

Optivid is a polished, end-to-end workflow for video generation. It gives you a fast CLI, a styled Gradio UI, and curated configs so you can iterate on prompts, images, or videos without fighting the setup.

---

## 🌟 Highlights

- 🧠 **Multi-scale pipelines** with smart presets
- 🖼️ **Text → Video**, **Image → Video**, **Video → Video**
- ⚙️ **Config-driven** runs (swap models or presets quickly)
- 💡 **ZeroGPU-friendly UI** with smart settings
- 📦 **Clean structure** with import-safe wrappers

---

## 🚀 Quickstart

### 1) Install

```bash
python -m venv .venv
. .venv/bin/activate  # Windows: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 2) Run the UI

```bash
python app.py
```

### 3) Run the CLI

```bash
python inference.py \
  --prompt "A neon-lit city at night with drifting rain" \
  --height 704 \
  --width 1216 \
  --num_frames 121 \
  --seed 42
```

---

## 🧭 Configs

- Model and pipeline configs live in `configs/`.
- Pick a config with `--pipeline_config` when using the CLI.

Example:

```bash
python inference.py \
  --pipeline_config configs/ltxv-13b-0.9.8-dev.yaml \
  --prompt "A cinematic drone shot of a desert canyon"
```

---

## 🖼️ Examples

Sample outputs live in:

- `examples/PtV/` (Prompt → Video)
- `examples/ItV/` (Image → Video)

---

## 🧱 Project Layout

```
.
- app.py                # Wrapper entry point for the UI
- inference.py          # Wrapper entry point for the CLI
- optivid/
  - cli.py              # Inference CLI implementation
  - web_ui.py           # Gradio app
  - __init__.py
- configs/
- ltx_video/
- examples/
- docs/
  - changelog.md
- requirements.txt
- LICENSE
```

---

## 🧪 Tips & Performance

- ⚡ Start with lower resolution for faster iteration.
- 🧊 Use smaller frame counts during prompt tuning.
- 🎯 Keep prompts focused; add cinematic descriptors only after the motion looks right.

---

## 📝 Changelog

See `docs/changelog.md`.

---

## 📄 License

MIT — see `LICENSE`.
