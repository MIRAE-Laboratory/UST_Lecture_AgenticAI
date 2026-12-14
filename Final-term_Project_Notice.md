# UST :: Agentic AI :: 2026-2 :: Final-term Project — Submission Notice

> The mid-term asked: *is this a good plan and a working proof-of-concept?*
> The final asks: **is this a finished, deployed tool that someone actually used — and did it help?**

## 1. Deadline

- **Friday, 18 December 2026, 24:00 (KST)**
- Submit by email to **hogeony@ust.ac.kr**
  or upload to **Google Drive ([drive.google.com/drive/folders/1jis2hNh8CX_YLEkByWDC3Z9-xmBDl1oI](https://drive.google.com/drive/folders/1jis2hNh8CX_YLEkByWDC3Z9-xmBDl1oI))**.
- A late file misses the Week 16 **Demo Day** screening, so there is no late submission.

## 2. Deliverables (submit everything at once)

| #          | Item                                  | Filename                            | Format                                                                                                                                                                                                            |
| ---------- | ------------------------------------- | ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1          | **Final report**                | StudentID_Name.md                   | What changed since the mid-term (spec → final), deployment description, usability evaluation results, utility evidence, and limitations                                                                          |
| 2          | **Completed & deployed app**    | as you wish                         | Runnable code (`requirements.txt`, `README.md`) **plus a way to use it without reading the code**: a deployed URL (Streamlit Cloud, Hugging Face Spaces, lab server, …) or a one-command local install |
| 3          | **Recorded video pitch**        | StudentID_Name.mp4                  | 3–5 minutes: the deployed app in use on real data, the before/after of your workflow, and the evidence that it helps                                                                                             |
| (optional) | **Usability evaluation record** | included in report or separate file | **Real users** (labmates, colleagues, classmates) tried the app on their own; what they did, what confused them, what you fixed                                                                             |

Name your files and zip them as `StudentID_Name.zip` (e.g. `03423035_HogeonSeo.zip`).

## 3. Sharing of submissions

- All submissions are shared with the class on **Monday, 21 December 2026** (the Week 16 **Final Showcase: Demo Day**):
  - the **merged video pitch** is uploaded and screened in class,
  - the **report** are published in the course **GitHub repository**,
  - classmates do a **peer review** using the same criteria below.
- Submitting means you agree to your video and code being shared with classmates for peer review. Remove any API keys, private data, or unpublished results before submitting.

## 4. Evaluation criteria — how they changed from the mid-term

The mid-term graded **planning and a PoC** (Creativity / Usefulness / Concreteness / Presentation).
The final grades the **finished product**: completion, deployment, usability, and demonstrated utility.

Each criterion is equally weighted and scored **0–3** (maximum 12 points).
Choose the descriptor that best matches the evidence; a score of 3 also requires meeting the requirements for 2. Judge the final scope described in the report, including any justified changes from the mid-term. Base scores on evidence in the report, app, and video; do not infer missing evidence.

| Criterion                      | 0                                                        | 1                                                                                                                                 | 2                                                                                                                                                                                   | 3                                                                                                                                                            |
| ------------------------------ | -------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Completion**           | The core task cannot be completed.                       | The core task works only partially or under ideal conditions.                                                                     | The stated core workflow works on real data, with meaningful errors communicated to the user.                                                                                       | The remaining stated features work, common failure cases are handled, and appropriate human review or control is built into the workflow.                    |
| **Deployment**           | The app cannot be run by an evaluator.                   | The app can be run from the repository with manual setup using the README.                                                        | An evaluator can use the app without the author's help through a deployed URL or a one-command local install.                                                                       | Setup and configuration are documented and reproducible; credentials are externalized, and the app does not depend on the author's machine-specific paths.   |
| **Utility Validation**   | No evidence or assessment of utility is provided.        | A benefit is claimed or illustrated, but not measured against a baseline.                                                         | A real task is compared with the manual workflow or an existing alternative using a relevant measure, such as time, errors, or output quality; the method and results are reported. | The comparison shows a benefit, includes the human effort needed to review or correct the output, and explains limitations and cases requiring human checks. |
| **Usability Evaluation** | No evidence of another person using the app is provided. | Someone other than the author tried the app, but fewer than two users operated it themselves or their feedback is not documented. | At least **2 users other than the author** operated the app themselves on a relevant task, and their feedback is documented.                                                  | At least one concrete change was made in response to that feedback, with the before and after described.                                                     |

For utility, compare the same or comparable tasks and use the same measure for both approaches. A small comparison is acceptable; report the number of cases and do not claim more than the evidence supports. A result that does not show improvement can still earn 2 points if the comparison and results are reported honestly.

The usability record may be included in the report or submitted separately; the separate file is optional. Describe what users attempted and observed without including private information. Peer review on Demo Day uses the same four criteria.

## 5. Self-check before you send

- [ ] ]Professor can open the app (URL or one command) and complete the core task without your help
- [ ] You have measured and reported the result of a real task **with** the tool and **without** it, including any human review or correction (time, errors, or quality)
- [ ] The report states honestly what the tool cannot do and where the human stays in control
- [ ] No API keys or private data are included
