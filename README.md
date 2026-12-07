<div align="center">

# SDI · Structural Drawing Intelligence

**Drawing checks that show their evidence.**

A beam appears twice on a structural drawing set: as a size label on the plan and as a row in the schedule.<br>
SDI reads the PDF set, pairs each plan with the schedule that governs it, and flags the size labels it reads that disagree.

<a href="https://youtu.be/SWdQu5wVlik"><img src="media/film-thumbnail.png" width="820" alt="Watch the SDI film on YouTube (4 min 54 s). The plan labels B10 as 230x600; the schedule lists B10 as 230x400. They can't both be right."></a>

### ▶ [Watch the film](https://youtu.be/SWdQu5wVlik) (4:54) &nbsp;·&nbsp; 📄 [Read the prototype summary](SDI-prototype-summary.pdf) (PDF, 2 pages)

Nittany AI Challenge prototype, December 2026

</div>

> [!NOTE]
> SDI is an independent student research prototype. This repository is a portfolio showcase. The source code is not publicly available.

---

## The problem

When the plan and the schedule disagree, someone has to ask which one to build. That question can come back from the field as a formal request for information, after the drawings are issued. SDI moves the check to the desk: it reads the drawing set the engineer already has and shows each disagreement with its evidence, while the question is still on paper.

## Measured on real drawings

| | |
| :---: | :---: |
| **106** size labels checked on a 7-sheet set, in **0.8 s** | **1 of 1** reported discrepancy confirmed on the drawing |
| **117 pages** read, 21 structural sheets found, **0** false findings | **57 / 57** hand-counted labels read correctly in 3 sampled regions |
| **624** steel size labels read on an 8-sheet extract | **32 / 32** AI cross-checked columns agree with the base plate schedule |

Three real drawing sets: a reinforced-concrete medical college (7 sheets), a publicly issued fire station (117 pages), and an 8-sheet extract of the Penn State ECoRE Building. Two non-drawing PDF reports served as negative tests: 0 findings. These are machine-assisted checks by an AI development agent. No independent engineer has reviewed them yet.

## How it works

<p align="center"><img src="media/workflow.png" width="440" alt="How SDI works. 1: Read the PDF set: find the structural sheets, their schedules and the size labels on the plans. 2: Compare each size label against the schedule that governs it. 3: Show the evidence: plan label and schedule row side by side, outlined on the drawing. 4: The engineer confirms or dismisses each finding. Optional: an AI cross-check, only with consent and schedule text only; SDI rejects any row that does not trace to the drawing text."></p>

SDI runs on the engineer's computer. It sends nothing unless the engineer runs the AI cross-check, and then it sends schedule text only: no images, no plan text, no file name.

## The app

<sub>Screenshots of the working prototype on <b>Cedar Annex</b>, a fictitious drawing set made for this page.</sub>

<p align="center"><img src="media/app-review.png" width="900" alt="Review tab: beam B4 is labelled 300 x 600 on plan S-101 and 300 x 450 in the S-501 schedule. The label is clouded in red on the drawing."></p>

**Discrepancy review.** The plan says 600, the schedule says 450. SDI clouds the label, shows both sources, and leaves the decision to the engineer.

<p align="center"><img src="media/app-inventory.png" width="900" alt="Inventory tab: label counts by size for each level, with links that step through each label on the drawing."></p>

**Inventory.** Label counts by size and level. Every row steps through its labels on the drawing.

<p align="center"><img src="media/app-coverage.png" width="900" alt="Coverage tab: three sheets read, schedule rows and plan labels per sheet, one architectural sheet skipped."></p>

**Coverage.** What SDI read, sheet by sheet, and what it skipped and why.

<p align="center"><img src="media/app-ai-check.png" width="900" alt="AI check tab: what is sent (schedule text only), where, the estimated cost, a preview link and an unticked consent box."></p>

**Optional AI cross-check.** Claude reads some schedules that the rules cannot. The engineer sees what is sent and what it costs, and nothing is sent until the box is ticked. SDI rejects any row Claude reports that does not trace to the drawing text.

## Limits

- Text-based PDFs only. There is no OCR.
- Some graphical and notes-style schedules are not interpreted by the rules. The optional AI cross-check reads some of them.
- Plans that give marks only (no size) cannot be size-checked.
- Counts are label instances, not physical members.
- SDI reports the disagreements it finds in the labels it can read. It does not find every error, and a clean result is not proof that the set is consistent.
- SDI checks the reading of the drawing, not the design. Every result needs an engineer's confirmation.

## Credits

**Brooks Estadt** · Architectural engineering, Penn State. An independent student research prototype for the Nittany AI Challenge.

- Concept, planning, technical review and development guidance: GPT (OpenAI).
- Implementation: Claude Code (Anthropic) and Kiro.
- In the app: optional AI reading by Claude (Anthropic), only with consent. PDF reading by PyMuPDF (Artifex).
- Film: composed with Remotion. Narration is an AI-generated voice (OpenAI text-to-speech). The founder segment is recorded in person.
- Drawings in the film: Medical College, Brookings Fire Station (issued publicly), Penn State ECoRE Building. Drawings on this page: fictitious.
- RFI context in the film: Navigant Construction Forum (2013).

Copyright, third-party notices and trademarks: [NOTICE.md](NOTICE.md).
