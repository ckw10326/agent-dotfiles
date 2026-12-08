# README 標準（GitHub Docs & Standard Readme 原始截錄）

- **來源 1**：https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes（GitHub Docs — About the repository README file）
- **來源 2**：https://github.com/RichardLitt/standard-readme/blob/main/spec.md（Standard Readme Specification）
- **擷取日期**：2026-12-08
- **狀態**：原始參考資料截錄（已去除網頁導覽列與頁尾雜訊），待後續知識萃取。

---

## 第一部分：GitHub Docs — About READMEs

### Purpose
You can add a `README` file to a repository to communicate important information about your project. A `README`, along with a repository license, citation file, contribution guidelines, and a code of conduct, communicates expectations for your project and helps you manage contributions.

A `README` is often the first item a visitor will see when visiting your repository. README files typically include information on:
- What the project does
- Why the project is useful
- How users can get started with the project
- Where users can get help with your project
- Who maintains and contributes to the project

### Discovery & Precedence on GitHub
- If you put your `README` file in your repository's hidden `.github`, root, or `docs` directory, GitHub will recognize and automatically surface your README to repository visitors.
- Precedence when multiple READMEs exist: `.github` directory → repository's root directory → `docs` directory.
- Content beyond 500 KiB will be truncated when viewed on GitHub.

### Built-in GitHub Features
- **Auto-generated table of contents**: GitHub automatically generates an Outline from section headings.
- **Section links**: Every heading gets an automatic anchor link.
- **Relative links and image paths**: GitHub transforms relative links (e.g., `[Contribution guidelines](docs/CONTRIBUTING.md)`) based on the current branch. Relative links are recommended over absolute links so clones still work.
- **Keep README focused**: A README should only contain information necessary for developers to get started using and contributing to your project. Longer documentation belongs in separate docs or wikis.

---

## 第二部分：Standard Readme Specification（standard-readme）

Designed for open source libraries (also applicable to documentation repositories and other languages).

### General Requirements
- Named `README` (uppercase) with format extension (e.g., `README.md`; for i18n, `README.<lang>.md` using BCP 47 tags).
- Sections must appear in the specified order; optional sections may be omitted.
- Must not contain broken links; code examples should be linted like project code.

### Standard Section Order
1. **Title** *(Required)* — Matches repository / folder / package name.
2. **Banner** *(Optional)* — Local image directly after title, no heading.
3. **Badges** *(Optional)* — Newline-delimited status badges, no heading.
4. **Short Description** *(Required)* — Under 120 characters, on its own line, matches GitHub repo description.
5. **Long Description** *(Optional)* — Broad overview in a few paragraphs so familiar readers can refresh their memory without paging down.
6. **Table of Contents** *(Required if > 100 lines)* — Links to all level-two headings starting with the next section.
7. **Security** *(Optional)* — Placed here if security concerns are critical.
8. **Background** *(Optional)* — Motivation, abstract dependencies, intellectual provenance.
9. **Install** *(Required for code; optional for docs repos)* — Code block showing installation steps and unusual dependencies.
10. **Usage** *(Required for code; optional for docs repos)* — Code block showing common usage (plus CLI subsection if applicable).
11. **Extra Sections** *(Optional)* — Any additional relevant sections placed between Usage and API.
12. **API** *(Optional)* — Exported functions/objects, or pointer to `API.md`.
13. **Maintainer(s)** *(Optional)* — People in charge of the repo with contact info.
14. **Thanks / Credits / Acknowledgements** *(Optional)*
15. **Contributing** *(Required)* — Where to ask questions, whether PRs are accepted, contribution requirements, link to `CONTRIBUTING` and Code of Conduct.
16. **License** *(Required, must be last)* — SPDX license identifier (or `UNLICENSED`) and license owner.
