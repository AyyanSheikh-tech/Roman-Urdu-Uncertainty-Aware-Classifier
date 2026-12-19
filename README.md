# The Classifier That Must Admit When It's Wrong — Variant B

An experimental Roman Urdu customer-message classifier (Artificial Intelligence Internship). The goal is to compare text classification models and evaluate whether confidence-based abstention improves safe routing, including noisy spelling.

**Status: proof of concept; not approved for production.** The selected model beat the majority baseline, but confidence-based abstention did not improve accuracy among accepted test predictions.

## Results

| Experiment | Validation accuracy |
|---|---:|
| Majority-class baseline | 16.67% |
| Word TF-IDF + Logistic Regression | 37.50% |
| Character TF-IDF + Logistic Regression | 50.00% |
| Combined Word + Character TF-IDF | 41.67% |
| Tuned Character TF-IDF | 41.67% |
| Multilingual Sentence Transformer + Logistic Regression | 45.83% |

The sentence embedding model was selected on validation data because misspelled accuracy was 50% (4/8), versus 25% (2/8) for character TF-IDF, at the cost of one fewer correct overall validation prediction. The small subgroup makes this preference provisional, not evidence of universal superiority.

| Independent test metric | Result |
|---|---:|
| Majority baseline | 20.83% (5/24) |
| Selected model, before abstention | 33.33% (8/24) |
| Improvement over baseline | 12.50 percentage points |
| Misspelled accuracy | 25.00% (3/12) |
| Non-misspelled accuracy | 41.67% (5/12) |
| Ambiguous accuracy | 25.00% (2/8) |
| Confidence threshold (chosen on validation) | 0.30 |
| Coverage | 37.50% (9/24) |
| Selective accuracy | 33.33% (3/9) |
| Human review | 62.50% (15/24) |
| Correct automated routing / all messages | 12.50% (3/24) |
| Incorrect automated routing / all messages | 25.00% (6/24) |

At 0.30, validation selective accuracy was 71.43% (5/7) but test selective accuracy was only 33.33%. Ten of 16 underlying test errors were withheld, but five correct predictions were also rejected. The confidence gate failed to enrich for correct predictions on this test set.

## Repository contents

- `Roman_Urdu_Uncertainty_Aware_Classifier.ipynb` — complete notebook, original Colab results, documented analysis and runnable prediction function.
- `data/roman_urdu_reviews.csv` — 120 synthetic messages (24 per class).
- `results/` — original evaluation CSVs, clarified final results table, per-class report and confusion matrix.
- `DATASET_CARD.md` — data creation and annotation rules.
- `MODEL_CARD.md` — intended use, limitations, review policy and deployment decision.
- `requirements.txt` — Python dependencies.
- `VERIFICATION.md` — checks performed when packaging.

## Reproduce locally

1. Extract the ZIP or clone the repository. Open a terminal in its root (where the notebook and requirements file sit).
2. Use Python 3.10+ (3.11 or 3.12 recommended) and an isolated virtual environment.
3. Install dependencies:

```bash
python -m pip install -r requirements.txt
python -m jupyter notebook
```

4. Open the notebook and run all cells sequentially. The CSV loads from `data/`; evaluation exports are written to `results/`.

Alternatively, open the notebook in Google Colab and upload `roman_urdu_reviews.csv` into the runtime root (the notebook falls back to this file if the data directory is absent). Install dependencies if needed using the setup cell. Run all cells. The first embedding model use requires internet access and approximately 471 MB of model weights plus dependencies; model weights are not included in the ZIP. No Hugging Face token is required for the public model under normal access conditions. Exact numerical reproducibility can vary with package/model revisions and hardware; the original Colab environment was not version-locked.

## Experiment design

Fixed 60/20/20 stratified split (72 train, 24 validation, 24 test; random_state=42). Text only is used as a feature; ID, ambiguity and spelling flags are metadata. TF-IDF vocabularies/IDF are fit on training data only; the grid search uses a pipeline within training folds. The final model and threshold were selected from training/validation experiments before test evaluation. The pre-trained transformer is frozen.

The five highest-confidence wrong test predictions are documented and analyzed in the notebook. Accuracy, precision, recall, confusion matrices and subgroup metrics are retained, including poor results.

## AI assistance

AI was used for synthetic data generation, coding guidance, explanation and notebook/documentation organization. The student ran the original experiments in Colab, shared outputs and made project design decisions during guided learning. The results are reported without concealing unsuccessful experiments. The package retains original observed scores; the audit did not independently rerun the pretrained transformer.
