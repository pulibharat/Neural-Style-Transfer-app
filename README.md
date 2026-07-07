the# Neural Style Transfer Flask App

> **🚀 Live Demo Available!** Try it now: [![Hugging Face Spaces](https://img.shields.io/badge/Hugging%20Face-Spaces-blue?logo=huggingface)](https://huggingface.co/spaces/24pa1a429/NST-1)

This repository contains a Flask-based demo for neural style transfer and the training code used to create the model.

## 📸 Demo

You can try the live demo here: **[Neural Style Transfer on Hugging Face Spaces](https://huggingface.co/spaces/24pa1a429/NST-1)**

Upload your content image and select a style to instantly transform it!

### Example Results

<div align="center" style="width: 100%; margin: 0 auto; padding: 0 20px;">
  <div style="margin: 20px 0;">
    <b>Input Image</b><br>
    <img src="Screenshot%202026-06-16%20222503.png" width="90%" style="max-width: 900px; height: auto;" alt="Input">
  </div>
  <div style="margin: 20px 0;">
    <b>Styled Output</b><br>
    <img src="Screenshot%202026-06-16%20222519.png" width="90%" style="max-width: 900px; height: auto;" alt="Output">
  </div>
</div>

---

## What to push to GitHub

Push the deployable code and UI files only:
- `app.py`
- `train.py`
- `utils/`
- `templates/`
- `static/`
- `Demo_IO_Images/`
- `requirements.txt`
- `.gitignore`
- `README.md`
- `Procfile` (optional for Heroku)

## What not to push

Do not push large or environment-specific files:
- `venv/`
- `experiment/`
- `content_data/`
- `content_img/`
- `style_data/`
- `style_img/`
- `mana/` (nested saved-model folder)
- `weights/`
- `*.pth` / `*.pt`

These files are excluded by `.gitignore`.

## Repository structure

```
/ (root)
  app.py
  train.py
  requirements.txt
  README.md
  Procfile
  .gitignore
  templates/
  static/
  utils/
  Demo_IO_Images/
  weights/         # not tracked by git
```

## Local setup

1. Create and activate a virtual environment:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

2. Install dependencies:

```powershell
python -m pip install -r requirements.txt
```

3. Create the `weights/` directory and add required model files:

```powershell
mkdir weights
```

Required files:
- `weights/vgg_normalised.pth`
- `weights/decoder_2.pth`

These weight files are intentionally not tracked in Git to keep the repository small.

## Run the Flask app

```powershell
python app.py
```

Then open:

```
http://localhost:5000
```

## Deployment notes

- Push only the code, UI, and config files listed above.
- Model weights are not in git.
- **VGG** (`vgg_normalised.pth`): auto-downloaded from the [AdaIN release](https://github.com/naoto0804/pytorch-AdaIN/releases/tag/v0.0.0) if missing.
- **Decoder** (`decoder_2.pth`): use **your trained checkpoint** — not the public `decoder.pth`.

### Deploy your trained `decoder_2.pth` on Render.

1. On GitHub: **Releases → Create a new release** → attach `decoder_2.pth` from your local `weights/` folder.
2. Copy the release asset URL (right-click the file → copy link).
3. In Render → **Environment** → add `DECODER_WEIGHT_URL` = that URL.
4. Build command (recommended):

```bash
pip install -r requirements.txt && python scripts/download_weights.py
```

5. Redeploy with **Deploy latest commit**.
- If deploying to Heroku or Render, the included `Procfile` uses `gunicorn` with a 300s timeout.
- On Render, set **Start command** to match the Procfile (or leave blank to use Procfile):
  `gunicorn --bind 0.0.0.0:$PORT --timeout 300 --workers 1 --threads 1 app:app`
- **Memory:** PyTorch + VGG needs more than **512 MB**. Free tier may hit `SIGKILL` / out of memory at 512px — use **Starter (1 GB+)** or set `INFERENCE_SIZE=384` (or `256`) in Environment.
- **Quality vs 502:** Render defaults to **256px** (stable). Local uses **512px**. For better deploy quality: upgrade to **1 GB+** and set `INFERENCE_SIZE=384` or `512`.
- Render defaults to Python 3.14; this app needs Python 3.12 for `torch==2.2.2`.
- Pin Python with a `.python-version` file containing `3.12` (do not use `3.12.17`; Render cannot install it).
- On Render, use **Manual Deploy → Deploy latest commit** so the build picks up the newest `main`, not an old failed deploy.

### Deploy on Hugging Face Spaces (recommended)

This repo now includes a `Dockerfile`, so you can deploy it as a **Docker Space**.

1. Create a new Space on Hugging Face.
2. Select **SDK: Docker**.
3. Connect your GitHub repo (`pulibharat/Neural-Style-Transfer`) or push this code to the Space repo.
4. In the Space settings, set hardware to at least CPU Basic (more RAM is better for PyTorch).
5. (Optional) Add env vars:
   - `INFERENCE_SIZE=256` for stability, `384` for better quality
   - `DECODER_WEIGHT_URL=<your decoder_2.pth release URL>` if you want to override the default

The container listens on port `7860` (Spaces default), and runs:

```bash
gunicorn --bind 0.0.0.0:7860 --timeout 300 --workers 1 --threads 1 app:app
```

If your first request is slow, that is expected while model weights download and load.

## Optional training

If you want to train new weights, run this:

```powershell
python train.py --batch_size 4 --epochs 10 --experiment big_Data --content_dir content_img --style_dir style_img
```

If you use a custom weights location,  update `app.py` or pass `--vgg'.
