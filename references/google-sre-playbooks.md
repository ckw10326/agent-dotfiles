# Google SRE Book — Playbook / Runbook 與維運原則（原始截錄）

- **來源 1**：https://sre.google/books/（Google SRE Books 入口）
- **來源 2**：https://sre.google/sre-book/introduction/（*Site Reliability Engineering*, Chapter 1: Introduction — Benjamin Treynor Sloss, ed. Betsy Beyer; CC BY-NC-ND 4.0）
- **擷取日期**：2026-12-08
- **狀態**：原始參考資料截錄（聚焦 Emergency Response / Playbook 與核心維運原則），待後續知識萃取。

---

## 核心名言

> Hope is not a strategy. — Traditional SRE saying

---

## Emergency Response & Playbooks（Runbook 的核心來源）

Reliability is a function of **mean time to failure (MTTF)** and **mean time to repair (MTTR)**. The most relevant metric in evaluating the effectiveness of emergency response is how quickly the response team can bring the system back to health—that is, the **MTTR**.

Humans add latency. Even if a given system experiences more actual failures, a system that can avoid emergencies that require human intervention will have higher availability than a system that requires hands-on intervention.

When humans are necessary, Google SRE found that **thinking through and recording the best practices ahead of time in a "playbook" produces roughly a 3x improvement in MTTR** compared to the strategy of "winging it."

- The hero jack-of-all-trades on-call engineer works, but the practiced on-call engineer armed with a playbook works much better.
- While no playbook is a substitute for smart engineers able to think on the fly, **clear and thorough troubleshooting steps and tips** are valuable when responding to a high-stakes or time-sensitive page.
- Google SRE relies on **on-call playbooks**, in addition to disaster role-playing exercises ("Wheel of Misfortune"), to prepare engineers to react to on-call events.

---

## 相關 SRE 核心維運原則（與 Runbook / 事故處理相輔相成）

### 1. Monitoring（三種有效監控輸出）
Monitoring should never require a human to interpret emails to decide whether action is needed. Valid outputs are:
- **Alerts**: Signify that a human needs to take action **immediately** in response to something happening or about to happen.
- **Tickets**: Signify that a human needs to take action, **but not immediately** (within a few days, no damage results).
- **Logging**: Recorded for diagnostic or forensic purposes; no one reads logs unless prompted.

### 2. Change Management（變更管理）
Roughly **70% of outages** are due to changes in a live system. Best practices use automation for:
- Implementing progressive rollouts
- Quickly and accurately detecting problems
- Rolling back changes safely when problems arise

### 3. Blame-Free Postmortem Culture（無指責事後檢討）
- Postmortems should be written for all significant incidents (even those that did not trigger a page, as they point to monitoring gaps).
- Establish what happened in detail, find all root causes, and assign actions to fix faults and improve future response—without blaming individuals.

### 4. Error Budget（錯誤預算）
- 100% is the wrong reliability target for almost all software services.
- Once product/business defines an availability target (e.g., 99.99%), the **error budget** is `1 - availability` (e.g., 0.01% allowed unavailability), aligning development velocity and operational stability.

### 5. SRE Book 相關章節目錄參考
- Chapter 10: Practical Alerting
- Chapter 11: Being On-Call
- Chapter 12: Effective Troubleshooting (`https://sre.google/sre-book/effective-troubleshooting/`)
- Chapter 13: Emergency Response
- Chapter 14: Managing Incidents
- Chapter 15: Postmortem Culture: Learning from Failure
- Chapter 28: Accelerating SREs to On-Call and Beyond (`https://sre.google/sre-book/accelerating-sre-on-call/`)
