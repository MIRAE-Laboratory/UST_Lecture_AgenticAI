# UST :: Agentic AI :: 2026-2 :: Final-term Project — Submission Notice

> The mid-term asked: *is this a good plan and a working proof-of-concept?*
> The final asks: **is this a finished, deployed tool that someone actually used — and did it help?**

## 1. Deadline

- **Friday, 18 December 2026, 24:00 (KST)**
- Submit by email to **hogeony@ust.ac.kr**
  or upload to **Google Drive** (link will be shared in the LMS).
- A late file misses the Week 16 **Demo Day** screening, so there is no late submission.

## 2. Deliverables (submit everything at once)

| # | Item | Filename | Format |
| - | ---- | -------- | ------ |
| 1 | **Final report** | StudentID_Name.md | What changed since the mid-term (spec → final), deployment description, usability evaluation results, utility evidence, and limitations |
| 2 | **Completed & deployed app** | as you wish | Runnable code (`requirements.txt`, `README.md`) **plus a way to use it without reading the code**: a deployed URL (Streamlit Cloud, Hugging Face Spaces, lab server, …) or a one-command local install |
| 3 | **Usability evaluation record** | included in report or separate file | At least **2 real users** (labmates, colleagues, classmates) tried the app on their own; what they did, what confused them, what you fixed |
| 4 | **Recorded video pitch** | StudentID_Name.mp4 | 3–5 minutes: the deployed app in use on real data, the before/after of your workflow, and the evidence that it helps |

Name your files and zip them as `StudentID_Name.zip` (e.g. `02523035_MinhLeTran.zip`).

## 3. Sharing of submissions

- All submissions are shared with the class on **Monday, 21 December 2026** (the Week 16 **Final Showcase: Demo Day**):
  - the **merged video pitch** is uploaded and screened in class,
  - the **report and code (possible)** are published in the course **GitHub repository**,
  - classmates do a **peer review** using the same criteria below.
- Submitting means you agree to your video and code being shared with classmates for peer review. Remove any API keys, private data, or unpublished results before submitting.

## 4. Evaluation criteria — how they changed from the mid-term

The mid-term graded **planning and a PoC** (Creativity / Usefulness / Concreteness / Presentation).
The final grades the **finished product**: completion, deployment, usability, and demonstrated utility.

Each criterion is scored **0–3** (maximum 12 points).

| Criterion | 0 | 1 | 2 | 3 |
| --------- | - | - | - | - |
| **Completion** (완성도) | PoC unchanged since mid-term; core features missing or broken | Core flow works, but errors or missing inputs crash it | All promised features work; failure states handled gracefully | Also polished: clear UI, sensible defaults, human control points (HITL/HOTL) where they belong |
| **Deployment** (배포) | Runs only on the author's machine with manual setup | Runs from the repo after following the README | **Deployed**: a URL or one-command install that a stranger can use without help | Also maintainable: config/API keys externalized, data paths robust, basic logging or audit trail |
| **Usability evaluation** (사용성 평가) | No one but the author has used it | A user watched the author demo it | **≥2 real users operated it themselves**; their feedback is documented | Also acted on: at least one concrete change was made because of the feedback, and the before/after is shown |
| **Utility validation** (효용성 검증) | No evidence that it helps the research task | Claimed benefit, but no comparison or measurement | **Measured** on a real task: time saved, errors caught, or quality improved vs the manual baseline | Also honest: limitations quantified, cases where the tool fails or the human must still check are stated |

Peer review on Demo Day uses the same four criteria.

## 5. Self-check before you send

- [ ] Someone who is not you can open the app (URL or one command) and complete the core task without your help
- [ ] At least 2 real users tried it, their feedback is written down, and at least one change traces back to it
- [ ] You can show, with a real example, what is better **with** the tool than **without** it (time, errors, or quality)
- [ ] The report states honestly what the tool cannot do and where the human stays in control
- [ ] No API keys or private data are included
