# PLSI Lab for Cursor

Cursor plugins from [PLSI](https://longevitygrok.si/).

| Plugin | What it does |
|---|---|
| [`lab-journal`](plugins/lab-journal/) | A wet-lab notebook with versions, signing and tested bench numbers |
| [`lab-report`](plugins/lab-report/) | A blood test read with tested code, and your blood-test age |
| [`trial-scout`](plugins/trial-scout/) | Recruiting clinical trials near you, with eligibility checked |
| [`med-check`](plugins/med-check/) | FDA label warnings that name your other medicines and supplements |
| [`visit-prep`](plugins/visit-prep/) | A printable one-page summary before a doctor's visit |

## Testing

No accounts or credentials. The plugins run on macOS or Linux (Windows through WSL) with Python 3.11+, pydantic 2
and PyYAML; if those are missing, the agent offers to set up a private environment with uv.

### Locally

```sh
git clone https://github.com/austiugova/plsi-lab && cd plsi-lab
node scripts/validate-template.mjs
python3 plugins/lab-report/scripts/install.py install --home /tmp/plsi-test/lab-report
```

The validator ends with `Validation passed`; the installer prints `"ok": true` with a passing self-test. Swap
`lab-report` for `lab-journal`, `trial-scout`, `med-check` or `visit-prep` to check the others.

### In Cursor

Install the plugins from this repository, then try:

- Lab Report: `/lab-read` with `drawn 2026-11-20, male, born 1975, albumin 4.5 g/dL, creatinine 0.9 mg/dL,
  glucose 90 mg/dL, CRP 0.1 mg/dL, lymphocytes 30 %, MCV 90 fL, RDW 12.5 %, alkaline phosphatase 60 U/L,
  WBC 6.0 10*3/uL` gives the values and a PhenoAge; no printed lab range, so no position against one.
  `/lab-card` opens a one-page card.
- Trial Scout: `/trials-find` type 2 diabetes near Boston, age 55, male; then `/trial-show` with one of the NCT
  IDs it finds.
- Med & Supplement Check: `/med-check` warfarin with St. John's wort quotes the FDA label warning and its link.
- Visit Prep: `/visit-prep` after the Lab Report step gives a printable one-page summary.
- Lab Journal: `/journal-today`, then `/journal-calc` for a 1:10 dilution to 50 µL, then `/journal-page` to open
  the notebook.

### In a Grok bot

Send the bot:

> Clone https://github.com/austiugova/plsi-lab, run `python3 plugins/lab-report/scripts/install.py install`,
> then follow `plugins/lab-report/skills/lab-report/SKILL.md`.

Then ask it the same things as in Cursor, for example "read this blood test" with a lab PDF attached. The same
works for the other plugins with their folder names. When Python 3.11+ with pydantic and PyYAML is missing, the
skill has the bot ask you before `install --with-deps` sets up a private Python.

Trial Scout and Med Check call the public ClinicalTrials.gov and openFDA APIs; the rest works offline.
