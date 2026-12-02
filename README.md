# Thai Adult Disease Screening Guide
### Which health checks an adult needs, by age, sex and risk, following the Thai DMS 2565 guideline

A bedside and teaching tool by Warodom Phaenthong, M.D. It is one self-contained HTML page
(`adult-screening.html`, opened by `index.html`) that runs in the browser, with no installation and
no data sent anywhere. Thai and English.

It is decision support for healthcare professionals. It does not replace the source guidelines,
your hospital's protocols or clinical judgement.

**Open it:** https://sirmarkthemighty-ctrl.github.io/Adult_Screening_Guide/

## What it does

- **Enter age and sex** and the guide lists the physical exams, laboratory tests and cancer screening
  that apply, grouped as Physical, Labs / NCDs and Cancer, with an "All" view.
- **Risk factors** (metabolic, kidney, liver, infection, family history, bowel, breast, cervix and
  pregnancy, thyroid, smoking, work hazards) add or change cards. Cards that apply only to a risk group
  show greyed until the risk is ticked, and each card's risk factors can be ticked from the card itself.
- **Each card is grouped by source:** the Thai Department of Medical Services (DMS 2565) guideline first,
  then other Thai and international guidelines by name, with the DMS evidence grade (ก1–ง2) and other
  guidelines' grades where they give one.
- **Tests that are not recommended** for routine screening (chest X-ray, PSA, tumor markers, routine
  thyroid panel, ECG and others) appear in their sections with the reason and source.
- **Age table** showing every test across ages 18–85, a patient summary to copy, and a references list.
- Colour-coded folding sections, light and dark themes, phone layout.

Tap the version badge next to the title for the changelog.

## Main sources

- Department of Medical Services (DMS), Ministry of Public Health. Guideline for necessary and
  appropriate health check-ups for the public, 2565 (2022)
- Other Thai guidelines: hypertension 2567, dyslipidemia 2567, diabetes 2566, CKD 2565, obesity 2568,
  hepatitis B/C 2569, HCC 2564, cirrhosis 2568, HIV 2564/65 and PrEP 2568, TB Division 2568,
  RTCOG gynecologic cancer screening 2568, NCI colorectal 2564 and breast, Thai Osteoporosis Foundation
  2564, Endocrine Society of Thailand thyroid 2568, NHSO benefit handbook 2569
- International where no Thai guideline covers the item: USPSTF (lung, ECG, ovarian, pancreatic) and
  the US NCI PDQ summary

Where a source is missing, the app says so rather than filling the gap. Where two DMS pages disagree,
the card states both.

## Editing

The page is hand-edited as a single file; there is no build step. Open `adult-screening.html` in a
browser to check a change, and check the phone layout at 375 px before publishing.

## Licence

Code, layout and the screening logic: Creative Commons Attribution-NonCommercial-ShareAlike 4.0
International (CC BY-NC-SA 4.0) — see `LICENSE` and `NOTICE`. The guideline content summarised on the
cards belongs to its publishers.
