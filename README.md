# SchemeNotice AI

**Tagline:** India publishes thousands of scheme notices; nobody reads them. SchemeNotice AI turns a government scheme PDF into a plain-language explainer in the reader's language, with citations.

**Track:** Patram Innovision, Track 1 (BharatGen Playground, no code).

## The problem
Official scheme notices (state and central) are dense PDFs full of legalese. People who qualify for benefits often cannot parse them: what is the benefit, who is eligible, what documents, what is the last date, where to apply. The information exists; comprehension does not.

## What this build does
1. Reads a govt scheme/notice PDF with **Patram 1.5** (BharatGen Playground workflow, no code, no GPU).
2. Extracts a fixed field set: scheme name, department, benefit type and amount, eligibility conditions, required documents, deadlines, application channel, exclusions.
3. Generates a **plain-language explainer** in Marathi and Kannada (Hindi fallback), every claim tagged with the page number it came from.
4. Flags fields the model could not find from the PDF, instead of guessing.

## Where it stops (honest limits)
- Field extraction is only as good as the PDF; scans with poor OCR degrade accuracy and the workflow reports low-confidence fields rather than inventing them.
- The explainer summarizes what the notice says; it is not legal advice and does not interpret eligibility ambiguities.
- Regional languages supported via Patram 1.5's multilingual output; dialects are not covered.

## Evaluation (reproducible)
`eval/run_eval.py` scores field extraction against a labelled set of public scheme notices (synthetic/public docs only) and prints field-level accuracy. One number target: **>= 85% field-level accuracy on the public set** (see eval/README).

## Repo map
- `playground/` exported BharatGen Playground workflow (added after building in the Playground).
- `samples/` pointers to public scheme notices used as test input.
- `eval/` evaluation script + labelled set.
- `docs/` write-up for submission (max 2 pages).

## Checklist (submission)
- [x] Registered on HackerEarth (Fo persona, event bharatgen-hackathon-2026, Dec 18-28)
- [x] Playground workflow built and exported (playground/My-workflow.json)
- [x] Eval + labelled set: 15 docs, 87% field accuracy (eval/README.md)
- [x] 2-page write-up with the one real number (docs/SUBMISSION.md)
- [ ] <=3 min demo video
- [ ] Submit on HackerEarth dashboard before Dec 28
