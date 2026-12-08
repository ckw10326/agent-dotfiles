# Design Docs at Google（原始截錄）

- **來源**：https://www.industrialempathy.com/posts/design-docs-at-google/（Malte Ubl, 2020-07-06）
- **擷取日期**：2026-12-08
- **狀態**：原始參考資料截錄（已去除留言區與網頁雜訊），待後續知識萃取。

---

## 核心定位

One of the key elements of Google's software engineering culture is the use of **design docs** for defining software designs. These are relatively informal documents that the primary author(s) create before embarking on a coding project. The design doc documents the high-level implementation strategy and key design decisions, with emphasis on the **trade-offs** considered during those decisions.

> As software engineers our job is not to produce code per se, but rather to solve problems.

### Functions in the Software Development Lifecycle
1. Early identification of design issues when making changes is still cheap.
2. Achieving consensus around a design in the organization.
3. Ensuring consideration of cross-cutting concerns.
4. Scaling knowledge of senior engineers into the organization.
5. Forming the basis of an organizational memory around design decisions.
6. Acting as a summary artifact in the technical portfolio of the software designer(s).

---

## Anatomy of a Design Doc（常見結構）

Rule #1: Design docs are informal documents—write them in whatever form makes the most sense for the particular project. Common sections:

1. **Context and scope**
   - Rough overview of the landscape and what is being built. Succinct, objective background facts (not a requirements doc).
2. **Goals and non-goals**
   - Short bullet list of goals and—often more importantly—**non-goals** (things that could reasonably be goals, but are explicitly chosen not to be goals).
3. **The actual design**
   - Start with an overview, then go into details. Focus on **trade-offs** and show why the chosen solution best satisfies the goals.
   - Common subtopics:
     - **System-context-diagram**: Shows how the system fits into the larger technical landscape.
     - **APIs**: Sketch relevant APIs without copy-pasting verbose formal definitions that quickly go stale.
     - **Data storage**: Discuss rough storage approach and trade-offs (avoid pasting full schemas).
     - **Code and pseudo-code**: Rarely needed except for novel algorithms; link to prototypes instead.
     - **Degree of constraint**: Clarify whether it is greenfield (wide solution space) or heavily constrained (legacy system / library constraints).
4. **Alternatives considered**
   - One of the most important sections: lists reasonable alternatives and explains their trade-offs and why they were not selected.
5. **Cross-cutting concerns**
   - Short sections addressing security, privacy, observability, logging, etc., ensuring they are considered from the ground up.

---

## Length & When NOT to Write a Design Doc

- **Length**: Sufficiently detailed yet short enough to be read by busy people.
  - Larger project: ~10–20 pages.
  - Incremental improvements / sub-tasks: **1–3 page "mini design doc"** (same steps, more terse).
- **When NOT to write one**:
  - Writing design docs is overhead. Only write one when the solution is **ambiguous** (problem or solution complexity) and consensus / senior review / documentation outweighs the cost.
  - If a doc is just an implementation manual with no trade-offs or alternatives, it is better to write the code directly.
  - Prototyping ("I tried it out and it works") can be part of design doc creation.

---

## The Design Doc Lifecycle

1. **Creation and rapid iteration**: Draft and iterate rapidly with close teammates who know the problem space.
2. **Review**: Share with a wider audience (lightweight comment threads or formal design review meetings) to catch issues early when changes are still cheap.
3. **Implementation and iteration**: Update the design doc when implementation collides with reality (or link amendment docs from the original doc).
4. **Maintenance and learning**: Even if docs drift over time, they remain the most accessible entry point to understand the original thinking ("Where is the design doc?"). Re-reading your own design docs 1–2 years later is a great way to improve engineering judgment.

---

## Quick Decision Checklist

Consider writing a design doc if you answer **yes to 3 or more**:
- Are you unsure about the right software design, and would upfront investigation add certainty?
- Would it help involve senior engineers who cannot review every code change?
- Is the design ambiguous or contentious such that organizational consensus is valuable?
- Does the team sometimes overlook privacy, security, logging, or other cross-cutting concerns?
- Is there a strong need for high-level insights into legacy system design?
