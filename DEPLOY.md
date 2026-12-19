# VoiceGuard deployment

VoiceGuard is a rebranded deployment of the original [SpoofSentinel](https://github.com/igmoiiz/SpoofSentinel) course project. The trained checkpoint is served from the original [Hugging Face mirror](https://huggingface.co/igmoiiz/SpoofSentinel) and is verified by SHA-256 at image build time. Credit for the research, data experiments, and model belongs to the original authors.

## Local API

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r api/requirements.txt
pip install -e . --no-deps
Invoke-WebRequest -Uri "https://huggingface.co/igmoiiz/SpoofSentinel/resolve/c191a1971d915f3b6fc639ae553ac6156d05ac7a/api/model/best.pt" -OutFile api/model/best.pt
uvicorn api.main:app --host 0.0.0.0 --port 8000
```

Open <http://localhost:8000>. Health: `/health`, model info: `/model-info`, docs: `/docs`.

## Verify before deploying

```powershell
python -m ruff check src tests scripts api
python -m pytest -q
```

The CI workflow runs the same checks plus a Docker build and smoke test on every push to `main`.

## Render free web service

`render.yaml` defines a free Docker web service named `voiceguard` built from `api/Dockerfile`.

1. Push this repository to GitHub (branch `main`).
2. In Render: **New → Blueprint**.
3. Select this GitHub repository and click **Apply**.
4. Render builds the Dockerfile, downloads and checksums `best.pt`, then starts the service.
5. This deployment's public URL is `https://voiceguard-43cb.onrender.com` (`voiceguard` was already taken, so Render assigned the suffix `43cb`).

The free instance sleeps after 15 minutes idle; the first request after a pause takes about a minute.

To deploy a different checkpoint, update `MODEL_URL` and `MODEL_SHA256` in `api/Dockerfile`.
