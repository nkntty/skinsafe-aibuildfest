# SkinSafe – AI BuildFest 2026: Own Your AI

A personal cosmetic-ingredient checker fine-tuned with **Adaption** (Adaptive Data + AutoScientist).
Domain: Fashion & Beauty · Model: Qwen 3.5 2B + LoRA.

## Files
| File | What it is |
|---|---|
| `demo_kaggle.ipynb` | Load the AutoScientist checkpoint on a Kaggle T4, before/after comparison, 30-case evaluation, Gradio demo |
| `eval_cases.py` | Hand-written 30-case test set (expected verdicts + must-flag ingredients) |
| `pipeline.py` | The same Adaption pipeline via the Python SDK (invent → AutoScientist → download) |
| `eval_results.csv`, `eval_summary.md`, `eval_chart.png` | Evaluation outputs (base vs SkinSafe, all 30 answers) |
| `WRITEUP.md` | Project write-up |
| `VIDEO_SCRIPT.md` | Demo video script |

## Reproduce
1. Run the pipeline in the Adaption app (or `python pipeline.py invent|train|download` with `ADAPTION_API_KEY` set).
2. Upload `best-checkpoint.tgz` as a Kaggle Dataset.
3. Open `demo_kaggle.ipynb` on Kaggle (GPU T4, Internet on) and run all cells.

*Not medical advice.*
