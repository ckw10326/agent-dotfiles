# Semantic Versioning 2.0.0 / SemVer（原始截錄）

- **來源**：https://semver.org
- **擷取日期**：2026-12-08
- **狀態**：原始參考資料截錄（已去除語言切換清單與 BNF 語法細節），待後續知識萃取。

---

## Summary

Given a version number `MAJOR.MINOR.PATCH`, increment the:
1. **MAJOR** version when you make incompatible API changes
2. **MINOR** version when you add functionality in a backward compatible manner
3. **PATCH** version when you make backward compatible bug fixes

Additional labels for pre-release and build metadata are available as extensions to the `MAJOR.MINOR.PATCH` format.

---

## Introduction

In software management, "dependency hell" occurs when version lock (too tight) or version promiscuity (too loose) prevents safely moving a project forward.

Semantic Versioning solves this by defining a clear **public API** and communicating changes to it through specific increments in `X.Y.Z` (`Major.Minor.Patch`) so version numbers convey meaning about what changed from one version to the next.

---

## Semantic Versioning Specification (SemVer 2.0.0)

1. Software using Semantic Versioning **MUST** declare a public API (in code or documentation), which SHOULD be precise and comprehensive.
2. A normal version number **MUST** take the form `X.Y.Z` where `X`, `Y`, and `Z` are non-negative integers without leading zeroes. Each element MUST increase numerically (`1.9.0 -> 1.10.0 -> 1.11.0`).
3. Once a versioned package has been released, the contents of that version **MUST NOT** be modified. Any modifications MUST be released as a new version.
4. Major version zero (`0.y.z`) is for initial development. Anything MAY change at any time. The public API SHOULD NOT be considered stable.
5. Version `1.0.0` defines the public API.
6. **Patch version `Z`** (`x.y.Z | x > 0`) MUST be incremented if only backward compatible bug fixes are introduced.
7. **Minor version `Y`** (`x.Y.z | x > 0`) MUST be incremented if new, backward compatible functionality is introduced to the public API, or if any public API functionality is marked as deprecated. Patch version MUST be reset to `0` when minor version is incremented.
8. **Major version `X`** (`X.y.z | X > 0`) MUST be incremented if any backward incompatible changes are introduced to the public API. Patch and minor versions MUST be reset to `0` when major version is incremented.
9. **Pre-release version**: MAY be denoted by appending a hyphen and dot-separated identifiers after patch version (e.g., `1.0.0-alpha`, `1.0.0-alpha.1`, `1.0.0-rc.1`). Pre-release versions have lower precedence than the associated normal version.
10. **Build metadata**: MAY be denoted by appending a plus sign and dot-separated identifiers (e.g., `1.0.0-alpha+001`, `1.0.0+20130313144700`). Build metadata MUST be ignored when determining version precedence.
11. **Precedence**:
    - Major, minor, and patch are compared numerically: `1.0.0 < 2.0.0 < 2.1.0 < 2.1.1`.
    - Pre-release < normal version: `1.0.0-alpha < 1.0.0`.
    - Pre-release identifiers compared left to right (numeric < non-numeric; digits numerically, letters lexically in ASCII):
      `1.0.0-alpha < 1.0.0-alpha.1 < 1.0.0-alpha.beta < 1.0.0-beta < 1.0.0-beta.2 < 1.0.0-beta.11 < 1.0.0-rc.1 < 1.0.0`.

---

## Key FAQ

- **Initial development (`0.y.z`)**: Start at `0.1.0` and increment the minor version for each subsequent release.
- **When to release `1.0.0`?** If your software is used in production, has a stable API users depend on, or you worry about backward compatibility, it should already be `1.0.0`.
- **Accidentally released a breaking change as a minor version?** Fix the problem and release a new minor version restoring backward compatibility; never modify an already-released version.
- **How to handle deprecations?** (1) Update documentation to notify users, (2) issue at least one minor release with the deprecation before removing it in a new major release.
- **Is `v1.2.3` a semantic version?** Strictly speaking no—the semantic version is `1.2.3`, while `v1.2.3` is a common git tag naming convention (`git tag v1.2.3`).
