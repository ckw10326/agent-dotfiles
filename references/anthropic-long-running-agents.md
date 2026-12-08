# Effective Harnesses for Long-Running Agents（原始截錄）

- **來源**：https://www.anthropic.com/research/effective-harnesses-for-long-running-agents（Anthropic Engineering, 2025-11-26）
- **擷取日期**：2026-12-08
- **狀態**：原始參考資料截錄（已去除網頁導覽列與圖片雜訊），待後續知識萃取。

---

## 核心問題：The Long-Running Agent Problem

The core challenge of long-running agents is that they must work in **discrete sessions**, and each new session begins with **no memory of what came before**—like engineers working in shifts with no memory of the previous shift. Because context windows are limited and complex projects span multiple sessions, agents need a way to bridge the gap between sessions.

Even with context compaction, frontier models running in loops across context windows fail in two main patterns:
1. **Trying to do too much at once (one-shotting)**: Running out of context mid-implementation, leaving half-implemented, undocumented code for the next session to guess and untangle.
2. **Prematurely declaring victory**: Looking around after some features exist and declaring the entire job done, or marking features complete without proper end-to-end verification.

---

## Two-Part Architecture（雙階段框架）

1. **Initializer agent** (very first session):
   Uses a specialized prompt to set up the initial environment:
   - An `init.sh` script to start the development server / environment
   - A `claude-progress.txt` file that logs what agents have done
   - A structured feature list file (JSON) expanding requirements into end-to-end testable items
   - An initial `git commit` showing baseline files
2. **Coding agent** (every subsequent session):
   Makes **incremental progress** (one feature at a time), leaves the environment in a **clean state** (merge-ready, no major bugs, orderly and documented), commits progress to git with descriptive messages, and writes structured updates to the progress file.

---

## Environment Management（環境與狀態管理設計）

### 1. Feature List（結構化功能清單）
- Expand the user's initial prompt into a comprehensive list of end-to-end feature descriptions, all initially marked `"passes": false`.
- Example format (JSON chosen over Markdown because models are less likely to inappropriately overwrite JSON):
```json
{
  "category": "functional",
  "description": "New chat button creates a fresh conversation",
  "steps": [
    "Navigate to main interface",
    "Click the 'New Chat' button",
    "Verify a new conversation is created",
    "Check that chat area shows welcome state",
    "Verify conversation appears in sidebar"
  ],
  "passes": false
}
```
- Strongly instruct agents to only update the `passes` field and never remove or edit tests.

### 2. Incremental Progress & Git + Progress File
- Work on **only one feature at a time**.
- Commit progress to `git` with descriptive commit messages and write summaries in the progress file (`claude-progress.txt`).
- Allows agents to use `git` to revert bad changes, recover working states, and avoid guessing what happened previously.

### 3. End-to-End Testing
- Agents tend to mark features done after unit tests or basic `curl` checks without verifying end-to-end behavior.
- Explicitly prompting the agent to test end-to-end as a real user (e.g., via browser automation / Puppeteer MCP) dramatically improves bug detection.

---

## Getting Up to Speed（每回合開局標準流程）

Every coding agent session starts with predictable orientation steps:
1. Run `pwd` to confirm the working directory.
2. Read the `git` logs and progress files (`claude-progress.txt`) to see what was recently worked on.
3. Read the feature list file and choose the highest-priority incomplete feature.
4. Run `init.sh` to start the dev server and run a basic end-to-end smoke test **before** implementing a new feature, catching any pre-existing broken state immediately.

---

## Agent Failure Modes and Solutions（失敗模式與解法對照表）

| Problem | Initializer Agent Behavior | Coding Agent Behavior |
|---|---|---|
| Agent declares victory too early | Set up a structured JSON feature list with end-to-end descriptions. | Read feature list at session start; choose a single feature to work on. |
| Environment left buggy or undocumented | Initialize git repo and progress notes file. | Start by reading progress notes + git logs and running basic smoke test; end with git commit + progress update. |
| Marks features done prematurely | Set up feature list with verification steps. | Self-verify all features end-to-end; mark `"passes": true` only after careful testing. |
| Wastes time figuring out how to run app | Write an `init.sh` script to start the dev server. | Start the session by reading and running `init.sh`. |
