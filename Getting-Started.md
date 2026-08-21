# Getting Started

## Requirements

- Python 3.11+
- Node.js 20+
- Git
- Gemini and OpenRouter keys for the minimum production model routes

## Install

```bash
git clone https://github.com/BlockFrame/wiredframe-radar.git
cd wiredframe-radar
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
npm run install:frontend
cp .env.example .env
```

Add NVIDIA for the GLM fallback, GetXAPI for X collection, and Google for optional hero images.

## Safe local workflow

```bash
python -m unittest discover -s tests -p '*_test.py'
npm run check
npm run build
```

These tests mock external providers and should not consume paid quota. Run the pipeline only when the necessary keys and intended report date are understood:

```bash
python run_pipeline.py --date YYYY-MM-DD
npm run dev
```

Continue with the canonical [getting-started guide](https://github.com/BlockFrame/wiredframe-radar/blob/main/docs/getting-started.md), then review [[Sources and Models]] before changing collection or routing.
