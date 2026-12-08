# Diátaxis 技術文件框架（原始截錄）

- **來源 1**：https://diataxis.fr
- **來源 2**：https://diataxis.fr/start-here/
- **擷取日期**：2026-12-08
- **狀態**：原始參考資料截錄（已去除網頁導覽列與頁尾雜訊），待後續知識萃取。

---

## 核心概念

**Diátaxis** — A systematic approach to technical documentation authoring. (From Ancient Greek *dia* "across" and *taxis* "arrangement".)

Diátaxis solves problems related to documentation **content** (what to write), **style** (how to write it), and **architecture** (how to organise it).

The core idea of Diátaxis is that there are fundamentally **four identifiable kinds of documentation**, that respond to four different needs: **tutorials**, **how-to guides**, **reference**, and **explanation**. Each has a different purpose, and needs to be written in a different way.

---

## The Four Kinds of Documentation（四象限）

### 1. Tutorials（新手教學）
- A tutorial is a **lesson** that takes a student by the hand through a learning experience.
- Always practical: the user does something, under the guidance of an instructor.
- Purpose: develop skills and confidence in the student, not to get from A to B (like a driving lesson, or *"Let's create a simple game in Python"*).
- The user learns through what they do. The instructor is responsible for the learner's safety and success through written instruction alone.

### 2. How-to guides（操作步驟指南）
- Addresses a **real-world goal or problem** by providing practical directions to help the user who is in that situation.
- Always addresses an already-competent user. Concerned with **work** rather than study.
- Examples: *"How to configure frame profiling"*, *"Troubleshooting deployment problems"*.

### 3. Reference（技術規格與參考）
- Contains the **technical description — facts** — that a user needs in order to do things correctly: accurate, complete, reliable information, free of distraction and interpretation.
- Contains propositional or theoretical knowledge, not guides to action. Serves the user who is at **work**.
- Reference material is neutral. Where possible, its architecture should reflect the structure of the thing it describes (just like a map).

### 4. Explanation（原理解釋與背景）
- Provides **context and background**. Serves the need to understand and put things in a bigger picture.
- Joins things together and helps answer the question **why?** Can contain opinions and take perspectives.
- Belongs to propositional knowledge rather than action; serves the user's **study** rather than work.
- Keep tutorials free of heavy explanation—give minimal context and link to an explanation article for when the user is ready.

---

## The Diátaxis Map & Compass（分類羅盤）

Two axes divide the four types:
- **Action vs. Cognition**:
  - Tutorials and how-to guides are concerned with what the user **does** (action).
  - Reference and explanation are about what the user **knows** (cognition).
- **Study vs. Work**:
  - Tutorials and explanation serve the **acquisition of skill** (study).
  - How-to guides and reference serve the **application of skill** (work).

Crossing or blurring these boundaries is at the heart of a vast number of problems in documentation.

| If the content… | …and serves the user's… | …then it must belong to… |
|---|---|---|
| informs action | acquisition of skill | **a tutorial** |
| informs action | application of skill | **a how-to guide** |
| informs cognition | application of skill | **reference** |
| informs cognition | acquisition of skill | **explanation** |

---

## Working with Diátaxis（實作流程）

1. Consider what you see in the documentation in front of you right now.
2. Ask: is there any way in which it could be improved?
3. Decide on **one thing** you could do to it right now, however small, that would improve it.
4. Do that thing.
5. Repeat.

Diátaxis is a wholly pragmatic approach: you don't need to reorganize everything at once; improving one piece at a time gives clues for the next step.
