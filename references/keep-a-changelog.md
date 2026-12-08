# Keep a Changelog 1.1.0（原始截錄）

- **來源**：https://keepachangelog.com/en/1.1.0/
- **擷取日期**：2026-12-08
- **狀態**：原始參考資料截錄（已去除網頁導覽列與範例歷史版本清單雜訊），待後續知識萃取。

---

## 核心口號

> Don't let your friends dump git logs into changelogs.

---

## What is a changelog?

A changelog is a file which contains a curated, chronologically ordered list of notable changes for each version of a project.

## Why keep a changelog?

To make it easier for users and contributors to see precisely what notable changes have been made between each release (or version) of the project.

## Who needs a changelog?

People do. Whether consumers or developers, the end users of software are human beings who care about what's in the software. When the software changes, people want to know why and how.

---

## How do I make a good changelog?

### Guiding Principles
- Changelogs are for humans, not machines.
- There should be an entry for every single version.
- The same types of changes should be grouped.
- Versions and sections should be linkable.
- The latest version comes first.
- The release date of each version is displayed.
- Mention whether you follow Semantic Versioning.

### Types of changes
- **Added** for new features.
- **Changed** for changes in existing functionality.
- **Deprecated** for soon-to-be removed features.
- **Removed** for now removed features.
- **Fixed** for any bug fixes.
- **Security** in case of vulnerabilities.

### How can I reduce the effort required to maintain a changelog?
Keep an `Unreleased` section at the top to track upcoming changes. This serves two purposes:
- People can see what changes they might expect in upcoming releases.
- At release time, you can move the `Unreleased` section changes into a new release version section.

### 標準結構範例

```markdown
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.1.0] - 2019-02-15
### Added
- ...
### Changed
- ...
### Fixed
- ...
### Removed
- ...
```

---

## Can changelogs be bad?（反模式）

### Commit log diffs
Using commit log diffs as changelogs is a bad idea: they're full of noise. Things like merge commits, commits with obscure titles, documentation changes, etc.
The purpose of a commit is to document a step in the evolution of the source code. The purpose of a changelog entry is to document the noteworthy difference, often across multiple commits, to communicate them clearly to end users.

### Ignoring Deprecations
When people upgrade from one version to another, it should be painfully clear when something will break. It should be possible to upgrade to a version that lists deprecations, remove what's deprecated, then upgrade to the version where the deprecations become removals.
If you do nothing else, list deprecations, removals, and any breaking changes in your changelog.

### Confusing Dates
The advantage of dates formatted like `2017-07-17` (ISO 8601) is that they follow the order of largest to smallest units: year, month, and day. This format doesn't overlap in ambiguous ways with other regional date formats.

### Inconsistent Changes
A changelog which only mentions some of the changes can be as dangerous as not having a changelog. While many minor changes may not be relevant (e.g., removing a single whitespace), any important changes should be mentioned consistently so users can trust the changelog as a single source of truth.

---

## Frequently Asked Questions

- **Is there a standard changelog format?**
  Not really. Keep a Changelog aims to be a better convention gathered from observing good practices in the open source community.
- **What should the changelog file be named?**
  Call it `CHANGELOG.md`. (Some projects use `HISTORY`, `NEWS`, or `RELEASES`, but `CHANGELOG.md` makes it easier for end users to find consistently.)
- **What about GitHub Releases?**
  GitHub Releases turn git tags into release notes, but create a non-portable changelog that only lives inside GitHub and is less discoverable than standard uppercase files (`README`, `CONTRIBUTING`, `CHANGELOG.md`).
- **What about yanked releases?**
  Versions pulled due to a serious bug or security issue should still appear, marked clearly:
  `## [0.0.5] - 2014-12-13 [YANKED]`
- **Should you ever rewrite a changelog?**
  Sure. There are always good reasons to improve a changelog, such as adding missing releases or documenting a forgotten breaking change.
