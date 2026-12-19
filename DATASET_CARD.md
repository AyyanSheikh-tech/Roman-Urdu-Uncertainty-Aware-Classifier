# Dataset card

## Source and schema
120 fictional Roman Urdu customer support messages, generated with AI assistance for this assignment and intended to contain no real customer messages or PII. Messages include Roman Urdu-English code mixing. The data is a synthetic proof of concept, not a representative production corpus.

| Column | Meaning |
|---|---|
| id | Unique integer, 1–120 |
| message | Customer message text (only model input) |
| label | Single topic target |
| misspelled | 1 = deliberately introduced unusual spelling noise or shorthand |
| ambiguous | 1 = multi-intent, indirect or contextual ambiguity; primary label still assigned |

## Annotation guidelines

| Label | Primary routing intent | Example |
|---|---|---|
| billing | Payment, charge, invoice, refund or money-back | Paisay wapis kab milenge? |
| delivery | Tracking, shipping, dispatch or receiving a parcel | Parcel kab pohanchay ga? |
| product_help | Usage, compatibility, installation or troubleshooting | Is remote ko set kaise karein? |
| complaint | Dissatisfaction/negative experience without a more specific requested action | Staff ka rawayya bohat bura tha. |
| other | General availability, promotion, bargaining, store hours, greetings and out-of-scope inquiries | Apki shop Sunday ko khulti hai? |

Examples in the guidelines are illustrative, not data rows. For multiple intents, choose the primary requested business action. An explicit refund or payment resolution routes to billing, even if the underlying cause is a delivery or product issue. Specific shipping or technical requests route to delivery or product_help respectively. Use complaint when dissatisfaction is the primary purpose; do not use other as a substitute for uncertainty. Flag genuinely plausible multiple intents as ambiguous. These are project-specific rules, not universal business priorities.

## Composition
Each of five topics has 24 rows: 10 normal/unambiguous, 8 misspelled only, 3 ambiguous only, 3 both. Across all rows: 50 normal, 40 misspelled only, 15 ambiguous only, 15 both. Thus 55 are flagged misspelled and 30 ambiguous. Roman Urdu has no universal spelling standard; the spelling flag describes deliberate noise, not a judgment that native variants are inherently wrong.

## Data checks and limitations
The packaged dataset passed row/label/flag count, unique ID, missing/empty value, exact and whitespace/case-normalized duplicate checks. Average message length is 12.28 whitespace-delimited words. Semantic near-duplicate absence and label correctness have not been exhaustively independently verified. Synthetic generation can introduce unnatural patterns, label bias and vocabulary overlap; balanced classes need not reflect real traffic. Future improvement needs independent, consented and de-identified representative support data, revised boundary rules and multiple annotators, with grouped splitting if variants of the same base message are collected.
