# Daily Commit Backlog — VIAMRSH123 (profile README + resume)

This repo is the public GitHub profile page. It is a **claims document**: every line must be true
and checkable. A scheduled agent takes the **top unchecked item** and does it properly.

## Rules

1. **One item per run.** Finish it or leave it uncommitted.
2. **Verify against the source.** A claim about a project is checked against that project's code
   (siblings are cloned next to this repo), the resume PDF, or a live URL. If it cannot be
   verified, do not assert it; leave the item and say what a human must confirm.
3. **No filler.** No badge shuffling, wording churn, or reformatting. No commit beats a filler commit.
4. **Never fabricate** a project, metric, certification, URL or employer detail. Resume figures
   (CGPA, dates, targets) are VB's own; do not change them, and do not edit the PDF.
5. **Stage named paths only** (no `git add -A`). Conventional commit subject. Tick the item and
   append to the Log below in the same commit.
6. Verification for README-only commits: no executable file changed, and every link/claim touched
   was checked.

## Audit findings (2026-11-05)

Checked against sibling repos and `Viamrsh-Buyyani-Resume.pdf`.

## Queue

- [x] **P1 — Fix the tfs-suncons-website description.** The profile says "Next.js, Tailwind, GSAP".
      `tfs-suncons-website/package.json` has no `gsap` dependency and no source file imports it, and
      the repo README says "No animation library: motion is CSS" (the redesign of 22 Oct 2026).
      Replace GSAP with what the code uses (Next.js 16, React 19, Tailwind v4). Also flag to VB that
      `tfs-suncons-website/docs/05-design-direction.md` and `06-handover.md` still describe GSAP/Lenis
      (stale docs in that repo — raise there, not here).
- [ ] **P2 — Fix the Transaction-Fraud-Detector description.** The profile says "ensemble against
      baseline models, evaluated with recall weighted for false negatives". The repo's README and
      `fraud_detection.py` use Isolation Forest + Random Forest (scikit-learn only; no XGBoost, no
      separate baseline model, no recall weighting found) with Precision/Recall/F1. The resume
      describes a richer "Raksha Netra" system (XGBoost, ROC/PR curves). Reword to what the repo
      shows, or have VB point to where the extra work lives. Also note the resume calls it
      "Raksha Netra" while the repo is `Transaction-Fraud-Detector`.
- [ ] **P3 — Live-demo link needs human confirmation.** The "LIVE: 1 deployed app" badge and the
      `https://tfs-lead-intelligence.vercel.app` link could not be checked from the agent sandbox
      (no outbound access). `VBP/vercel.json` exists, so deployment config is real, but the URL
      appears in no VBP doc. VB to confirm it resolves; if not, remove link and badge.
- [ ] **P4 — Drug–Drug Interaction project has no link.** It is on the resume and the profile, but
      no repo of that name is in VB's cloned set. Either VB publishes a repo (then link it) or
      leaves it unlinked. Do not invent a URL. Its resume figures (0.90 severe recall, 0.80 macro
      F1, sub-10 ms) are described as *targets* there; the profile blurb must not state them as results.
- [ ] **P5 — "Currently: first research paper on model collapse" is unverifiable.** Nothing in any
      repo mentions it. VB to confirm it should stay; if there is a draft/preprint, link it.
- [ ] **P6 — Core-technologies chips vs evidence.** Chips for LangGraph, Flask, Streamlit, SQLAlchemy,
      Tailwind are backed by truvan-mapper (`langgraph`), Transaction-Fraud-Detector (`flask`), the
      resume, VBP and the website. Re-check Streamlit and OpenCV against actual repo code (only the
      resume claims them) and drop any chip with no supporting project.
- [ ] **P7 — Resume/profile consistency.** Resume lists "Raksha Netra" and a DDI project in
      Projects; profile lists skypulse-aat and tfs-suncons-website instead (coursework/business
      work). Not an error, but VB should decide whether to align the two. Human decision.
- [ ] **P8 — Pinned-repos note.** GitHub pinned repos are set in the web UI and cannot be committed.
      VB to confirm the six pinned repos match the "Notable projects" table.

## Needs a human (do not attempt)

- P3, P4, P5, P7, P8 above.
- Whether `dev` and `DEV-AAT` (look like the same air-quality EDA) should be merged — VB's call
  (tracked in those repos' backlogs; no repo is to be merged or deleted by the agent).

## Log

2026-11-05 - AUDIT - docs: add commit backlog from claims audit
2026-12-01 - P1 - docs: correct tfs-suncons-website stack in profile
