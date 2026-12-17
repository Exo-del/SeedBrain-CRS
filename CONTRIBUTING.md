# Contributing to SeedBrain-CRS

Thanks for your interest in improving SeedBrain-CRS, an AI-powered crop recommendation desktop app
built with Python, XGBoost, CustomTkinter and local GGUF explanations via llama.cpp.

## Before you start

- Check existing [issues](https://github.com/Exo-del/SeedBrain-CRS/issues) to avoid duplicates.
- Keep the project honest: report accuracy on real data, document dataset sources, and do not
  invent benchmarks or hard-code expected outputs.
- Respect the licenses and attribution of the underlying datasets (FAO/IFA FUBC, WorldClim 2.1).

## Reporting bugs

Open an issue with the bug report template and include:

- What you ran (release archive, source checkout or Docker)
- Expected and actual behavior, with logs or screenshots if useful
- Python version, OS and whether you trained the model or used the bundled artifacts

## Development setup

```bash
cd CRS_V2.5_Lite
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python main.py
```

For dataset work, run the scripts in `CRS_V2.5_Lite/` as documented in
[`CRS_V2.5_Lite/README.md`](CRS_V2.5_Lite/README.md).

## Pull requests

1. Fork the repository and create a branch from `main`.
2. Keep changes focused and follow the existing Python style.
3. Describe which tests or manual checks you ran (training, evaluation, GUI launch or release).
4. Update the README when metrics, data sources or user-facing behavior change.
5. Note that release tags are automated from `v*` or `CRS_V2.5_Lite-*` tags; do not hand-edit
   release artifacts in a pull request.

By contributing you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).
