# myRXPadi — Pharmacy Practice Companion

A free, offline-capable clinical reference tool built for pharmacists in active practice. Single HTML file. No login, no ads, no frameworks, no internet required after loading.

---

## Deploy to Vercel (2 minutes)

1. Go to [vercel.com](https://vercel.com) and sign in (free account)
2. Click **Add New → Project**
3. Choose **"Deploy without a Git repository"** (drag and drop)
4. Drag both `index.html` and `vercel.json` into the upload area
5. Click **Deploy**
6. Share the generated `.vercel.app` URL

> **After deploying:** Always open in a **private/incognito window** the first time, or do a hard refresh with `Ctrl+Shift+R` (Mac: `Cmd+Shift+R`) to bypass any cached old version.

---

## What's Inside

| Feature | Count |
|---|---|
| Dose calculator drugs | 49 (weight-based, age-banded, eGFR-adjusted) |
| Drug interaction pairs | 80 (with mechanism and management) |
| Flashcards | 183 across 35+ disease areas |
| Quiz questions | 40 |
| Clinical cases | 27 (including high-acuity scenarios) |
| Disease condition pages | 32 |
| Counselling script tabs | 7 (inhalers, insulin, anticoagulants, new Rx, paediatric, chronic disease, safety netting) |
| Drug combination guides | Cardiovascular, diabetes, antibiotics, pain ladder, palliative care |

---

## Dose Calculator

Every drug dose is calculated from the patient's **actual weight in mg/kg**, with:

- **Age bands** — neonate, infant, child, adult, elderly — each with different mg/kg values
- **Indication selection** — standard, severe, prophylaxis
- **eGFR-based renal adjustment** — applies dose reduction, frequency extension, or contraindication flag
- **Ambiguous frequencies** — drugs like Spironolactone show both once-daily and twice-daily options with the corresponding mg per dose for each

Fixed-dose drugs (statins, SGLT-2 inhibitors, Warfarin) are correctly marked as non-weight-based with a clinical explanation.

---

## Learning Modes

| Mode | How it works |
|---|---|
| **Flashcards** | Browse by category or all cards |
| **Spaced repetition** | SM-2 algorithm — cards resurface based on your performance |
| **Timed quiz** | 40 MCQ questions, scored with explanations |
| **Interleaved** | Random mix across all categories |
| **Clinical cases** | Structured vignettes with multi-part questions and full model answers |
| **Rx error trainer** | Identify and resolve common prescribing errors |

---

## Drug Interaction Checker

Type any two drug names and check for interactions. Each result shows:
- Severity (Major / Moderate / Minor)
- Mechanism of interaction
- Clinical management recommendation

---

## Counselling Scripts

Seven tabs of ready-to-use counselling language:
- MDI and DPI inhaler technique (including paediatric spacer use)
- Insulin starts, injection technique, sick day rules, basal titration
- Warfarin (diet, INR, missed doses, yellow book) and all four DOACs
- Top 10 new prescription counselling scripts (Metformin, Statins, ACEi, SSRIs, Levothyroxine, Beta-blockers, SGLT-2i, Antibiotics)
- Paediatric suspension dispensing, antibiotic suspension, eye/ear drops
- Chronic disease: Allopurinol initiation, AED counselling, Bisphosphonates
- Safety netting: red flag symptoms, anaphylaxis, opioid overdose, Methotrexate daily error, DKA on SGLT-2i, medicines reconciliation at discharge

---

## Technical Notes

- **Single file** — the entire app (`index.html`) is self-contained. No dependencies, no CDN calls required at runtime, no server-side code.
- **Fonts** load from Google Fonts on first visit (optional — degrades gracefully if offline).
- **Data** is stored in `localStorage` — flashcard progress and notes persist between sessions in the same browser.
- **Mobile** — responsive layout, works on iOS Safari and Android Chrome.
- **No tracking** — no analytics, no cookies, no data sent anywhere.

---

## Updating

To update the deployed app:
1. Download the new `index.html`
2. Go to your Vercel project → **Deployments** → **Redeploy** (or drag and drop the new file)
3. Hard refresh: `Ctrl+Shift+R`

---

## Disclaimer

Content is based on BNF, NICE, WHO, and ESC guidelines current at time of build. Always verify doses against the current BNF, SmPC, and local formulary before dispensing. Clinical judgement, hepatic function, concurrent medications, and patient-specific factors must always take precedence. This tool is a learning and reference aid — it does not replace professional clinical assessment.

---

*myRXPadi v8 — built for pharmacists, by pharmacists*
