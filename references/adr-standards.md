# Architecture Decision Records / ADR（原始截錄）

- **來源 1**：https://adr.github.io（ADR GitHub Organization 首頁）
- **來源 2**：https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions（Michael Nygard, 2011-11-15，CC0）
- **擷取日期**：2026-12-08
- **狀態**：原始參考資料截錄（已去除網頁導覽列與頁尾雜訊），待後續知識萃取。

---

## 第一部分：ADR GitHub Organization（adr.github.io）

### Motivation and Definitions

- An **Architectural Decision (AD)** is a justified design choice that addresses a functional or non-functional requirement that is architecturally significant.
- An **Architecturally Significant Requirement (ASR)** is a requirement that has a measurable effect on the architecture and quality of a software and/or hardware system.
- An **Architectural Decision Record (ADR)** captures a single AD and its rationale; put simply, ADR can help you understand the reasons for a chosen architectural decision, along with its trade-offs and consequences.
- The collection of ADRs created and maintained in a project constitute its **decision log**.
- All these are within the topic of **Architectural Knowledge Management (AKM)**, but ADR usage can be extended to design and other decisions (“any decision record”).

### Aim of the GitHub `adr` organization
- Motivate the need for and benefits of AD capturing and establish a common vocabulary.
- Strengthen the tooling around ADRs, in support of agile practices as well as iterative and incremental engineering processes.
- Provide pointers to public knowledge in the context of AKM and ADRs.

---

## 第二部分：Michael Nygard《Documenting Architecture Decisions》（2011）

### Context

Architecture for agile projects has to be described and defined differently. Not all decisions will be made at once, nor will all of them be done when the project begins.

Agile methods are not opposed to documentation, only to valueless documentation. Documents that assist the team itself can have value, but only if they are kept up to date. Large documents are never kept up to date. Small, modular documents have at least a chance at being updated.

Nobody ever reads large documents, either. Bite sized pieces are easier for all stakeholders to consume.

One of the hardest things to track during the life of a project is the motivation behind certain decisions. A new person coming on to a project may be perplexed, baffled, delighted, or infuriated by some past decision. Without understanding the rationale or consequences, this person has only two choices:
1. **Blindly accept the decision**: If the project accumulates too many decisions accepted without understanding, the development team becomes afraid to change anything and the project collapses under its own weight.
2. **Blindly change it**: Changing the decision without understanding its motivation or consequences could mean damaging the project's overall value without realizing it.

It's better to avoid either blind acceptance or blind reversal.

### Decision

We will keep a collection of records for "architecturally significant" decisions: those that affect the structure, non-functional characteristics, dependencies, interfaces, or construction techniques.

An architecture decision record is a short text file in a format similar to an Alexandrian pattern. Each record describes a set of forces and a single decision in response to those forces.

- Keep ADRs in the project repository under `doc/arch/adr-NNN.md` (modern conventions also use `docs/adr/` or `docs/DECISIONS.md`).
- Use a lightweight text formatting language like Markdown.
- Number ADRs sequentially and monotonically. Numbers will not be reused.
- If a decision is reversed, keep the old one around, but mark it as **superseded**.

#### Standard Format（5 個核心區塊）
- **Title**: Short noun phrases. E.g., `"ADR 1: Deployment on Ruby on Rails 3.0.10"`.
- **Context**: Describes the forces at play (technological, political, social, and project local), including tensions between them. Value-neutral, describing facts.
- **Decision**: Describes the response to these forces, stated in full sentences with active voice (`"We will …"`).
- **Status**: `proposed` (not yet agreed), `accepted` (agreed), or `deprecated` / `superseded` (with reference to its replacement).
- **Consequences**: Describes the resulting context after applying the decision—including positive, negative, and neutral consequences.

The whole document should be one or two pages long, written as a conversation with a future developer in full sentences organized into paragraphs.

### Status
Accepted.

### Consequences
- One ADR describes one significant decision for a specific project.
- The consequences of one ADR are very likely to become the context for subsequent ADRs.
- Developers and project stakeholders can see the ADRs even as team composition changes over time.
- The motivation behind previous decisions is visible for everyone, present and future. Nobody is left scratching their heads to understand, "What were they thinking?" and the time to change old decisions will be clear from changes in the project's context.
