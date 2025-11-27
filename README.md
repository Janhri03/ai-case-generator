#  AI Case Generator for Social Work Game

**Client:** A. Kingma (Tweekracht)\
**Institution:** Fontys ICT\
**Group Members:** Balabanov Georgi, Hristov Zhan, Ivan Setiawan, Matiushchenko Mykyta

---

##  Project Introduction

This project focuses on enhancing an existing educational board game used in Dutch social work training programs. The current board game - based on the Social Quality Theory - lets players step into real-world social cases and apply theoretical tools to solve them.

However, building such game cases is a highly manual process requiring hundreds of hours. Our goal is to **digitally innovate this creation process** through AI.

---

##  Assignment 1: AI Case Generator

**Target Group:** Game designers & teachers at Tweekracht\
**Main Goal:** Transform real-world case documents into playable game content using AI

### 📥 Input:
- Case documents (e.g. PDFs, .docx)
- Brief written summaries
- Interview reports or story overviews

### 📤 Output:
- Card-based game flows (1–6 steps, each with multiple options: A–E)
- Tags and dimensions aligned to Social Quality Theory
- Generated playable case (including winning/failure conditions)
- Human-like writing style aligned with original materials

###  Requirements:
- Structured output matching the original board game format (6 steps, branching choices)
- Easy-to-use interface for non-technical users
- Dutch language support (planned), currently prototyped in English
- Respect for IP and ethical data use (confirmed with client)

---

## Repository layout
```text
ai-case-generator-app/             # Git repo root
  README.md                        # This file
  .gitignore                       # Ignore Swift/Flutter build files
  docs/                            # Research docs, sprint logs, logic breakdowns
    sprint-1-backlog.md
    sprint-2-backlog.md
    game-logic-rules.md
  design/                          # AI visuals, Figma exports, UI sketches
    persona-mockups/
  cases/                           # Real-life input cases from client
    skatepark/
    pharmacy-case/
  ios/                             # Xcode SwiftUI project (if chosen)
  flutter/                         # Flutter app (if chosen)
```


> To clone this repo on another machine, use GitLab's Clone button (SSH/HTTPS), then follow platform-specific setup steps.

**Open & build instructions**
We will update this section once the development platform (Flutter or SwiftUI) is finalized. This will include local run commands and build tooling.

> 📁 To clone this repo: use GitLab's Clone button (SSH or HTTPS) and pull to your local machine. Then open the `ios/` or `flutter/` project based on your chosen tech stack.

---

##  Branching Strategy

We use short-lived, purpose-driven branches to maintain clarity and consistency:

- `feat/` – new features (e.g. `feat/card-generator`)
- `fix/` – bug fixes (e.g. `fix/login-redirect`)
- `ui/` – UI-only changes (e.g. `ui/adjust-button-layout`)
- `design/` – visual assets, Figma exports (e.g. `design/persona-mockups`)
- `docs/` – markdown documents only (e.g. `docs/sprint-2-retro`)
- `chore/` – setup, tooling, configs (e.g. `chore/add-eslint-config`)

###  Example Branch Names

- feat/card-generator-logic
- fix/card-linking-bug
- ui/card-style-updates
- docs/sprint-2-notes
- chore/update-readme

###  Example Commit Messages

- feat: implement card tag matching logic
- fix: resolve crash on step 5 replay
- ui: adjust padding on choice buttons
- docs: add game rule explanation
- chore: add .gitignore for Figma exports


---

##  Way of Working

- We use **Trello** for backlog, tasks, and sprint organization.
- Each Trello card = one unit of work with clear deliverables.
- Each task is linked to a corresponding Git branch.
- Branches merged into `main` only after review (via merge request).
- We prefer small merge requests (under 400 LOC changed).
- Every sprint ends with a demo and review session with client or teacher.

---

##  Platform Notes

| Feature               | Status                                |
|-----------------------|----------------------------------------|
| Target Platform       | Mobile-first (iOS/Android)             |
| Current Tech Choice   | TBD (Flutter vs. SwiftUI under review) |
| LLM Research          | In progress                            |
| AI Language Support   | English now, Dutch planned             |
| Client Case Data      | Available (Skatepark, Pharmacy WIP)    |
| AI Images / Avatars   | Experimental (e.g., character visuals) |
| Game Format           | 6-step card flow, A–D branching logic  |
| Privacy & IP          | Approved by client                     |

---


##  Future Plans

- Finalize LLM selection and test structured generation
- Add logic to generate 6-card flows with proper tags
- Improve Figma prototype to match gameplay reality
- Prepare working proof-of-concept for real data input
- Expand Dutch language support
- Integrate mobile-friendly interactions (voice, image, sensor, etc.)

---
