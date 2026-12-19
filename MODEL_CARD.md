# Model card — uncertainty-aware Roman Urdu classifier

## Overview
**Model status:** Experimental research prototype; do not deploy for autonomous ticket routing. The system uses frozen sentence embeddings from `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` (384 dimensions) and Logistic Regression (C=1.0, max_iter=2000, random_state=42). It outputs one of billing, delivery, product_help, complaint, other; it returns UNSURE when the maximum predicted probability is below 0.30. UNSURE is not a sixth training class.

## Intended and excluded use
Intended for demonstrating supervised classification, spelling-robustness evaluation and selective classification on synthetic Roman Urdu support messages. Suitable only for offline experimentation or human-supervised evaluation, not automated customer decisions, payment/refund authorization, escalation decisions, or unattended routing. Human staff should not rely on the model's scores as calibrated probabilities.

## Training and evaluation
120 invented examples, 24 per class. 72/24/24 stratified train/validation/test split. Training-only vocabulary fitting and cross-validation were used in TF-IDF experiments. The transformer was not fine-tuned. On validation, the selected model achieved 45.83% overall and 50% misspelled accuracy, versus 50% and 25% for the character model; the spelling-specific goal motivated selection. A 0.30 threshold was selected on validation, not the independent test. The test set was not used to adjust the threshold. Small validation size means both selections are uncertain.

| Test class | Precision | Recall | F1 | Support |
|---|---:|---:|---:|---:|
| billing | 0.40 | 0.40 | 0.40 | 5 |
| delivery | 0.40 | 0.40 | 0.40 | 5 |
| product_help | 0.33 | 0.25 | 0.29 | 4 |
| complaint | 0.33 | 0.60 | 0.43 | 5 |
| other | 0.00 | 0.00 | 0.00 | 5 |

Raw test accuracy was 33.33% (8/24) versus 20.83% for the majority baseline, with macro F1 approximately 0.30. Misspelled messages: 3/12 correct (25.00%); non-misspelled: 5/12 (41.67%). Ambiguous: 2/8 correct (25.00%); non-ambiguous: 6/16 (37.50%). The other class had zero recall.

## Uncertainty and human review
At 0.30 threshold the validation data yielded 71.43% selective accuracy at 29.17% coverage. On test, the same threshold accepted nine messages: three correct and six incorrect, giving 33.33% selective accuracy and 66.67% selective risk. Fifteen were deferred (five correct underlying predictions, ten wrong), so 62.50% required human review. All five delivery messages were deferred. Only three of 24 test messages were automatically routed correctly.

The threshold is an experimental policy, not a safety guarantee. Confidence is not calibrated and failed to reliably rank correctness on test. **Currently all messages, including those meeting the threshold, require human verification.** A future validated system must always defer low confidence, unfamiliar language, unclear or multi-intent messages and sensitive billing/payment decisions; human operators retain control. Do not treat human-reviewed predictions as automatically correct when reporting metrics.

## Limitations and improvement
- Small, synthetic, balanced data may not represent real communication or class frequencies.
- Roman Urdu spelling variation and code mixing are difficult; severe spelling distortions can be missed.
- Complaint vs technical help and availability vs product help overlap; model missed refund priority in actual mistakes.
- The frozen multilingual model is not known to be optimized for Roman Urdu support usage.
- Small validation/test samples and uncalibrated confidence prevent reliable performance guarantees.
- Future data should include independently authored, consented and appropriately de-identified representative examples, spelling variations, difficult multi-intent cases, minority intents and multilingual/OOD messages. Obtain multiple annotators and adjudicate disagreements.
- Use additional training data, normalization/augmentation grouped by original message, domain-adapted embeddings, probability calibration and a separate new held-out evaluation. Set business-specific risk/coverage limits and require a human-supervised pilot before considering automation.

## Disclosure
AI assisted dataset creation, code and documentation during guided study. Original Colab evaluation results were retained. No claim of real-world reliability is made.
