# Implementation roadmap
| Phase | Scope | Exit gate |
|---|---|---|
| 1 | Foundation: path safety, transactional writes, limits, updater trust/rollback | Security and recovery regressions pass; no data loss in failure tests |
| 2 | Modular architecture, backend interfaces, platform adapters | Existing commands and behaviors preserved; integration tests pass |
| 3 | Performance: streaming, cancellation, indexing, native backend evaluation | Reproducible benchmark comparison; no unexplained regressions |
| 4 | GUI prototype, typography, accessibility | Framework decision recorded; UI tests and real screenshots reviewed |
| 5 | Cross-platform | Windows/macOS/Linux CI; Windows installer/portable, macOS DMG, Linux AppImage/DEB first; signing/notarization where appropriate |
| 6 | Unboxed 2.0 | Owner approval, beta feedback, release checks and documented rollback |
## Feature backlog
High: batch extraction, archive tabs, task queue, compression presets (fast/balanced/max/store), archive editing, checksums, Zstandard. Later: previews, multipart, nested archives, drag-out, duplicates, password vault (threat model required), repair.
## CI and release gates
Current workflow is Windows-only and automatically publishes new version on main. Preserve existing GUI and install/uninstall tests; add Linux/macOS matrix, malicious fixture tests, fuzzing, stress tests, type/lint checks, dependency audit, signed artifacts, SBOM and rollback tests. Restrict release permissions to release job; protect main and require checks/owner approval. Do not bump version until intentional release. Test installer/updater with genuinely different builds, failure injection and recovery. Avoid promising platform support before validation.
