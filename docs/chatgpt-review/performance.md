# Performance and architecture
Baseline findings: unboxed.py ~2,070 lines, unboxed_core.py 938 lines. Preserve existing core/GUI separation.
- 7z watcher walks staging tree every 250ms (core:545–595); replace with backend progress events or bounded sampling.
- 7z extraction/test cancellation is incomplete; use cancellable workers or isolated processes and guaranteed cleanup.
- CLI extraction reads stdout synchronously and drains stderr after wait (core:692–727); drain both concurrently, bound logs, enforce timeouts, terminate and reap process trees on cancellation.
- open_member for 7z and CLI materializes complete contents in RAM (core:597–606,729–736); stream to bounded temp files.
- GUI populate rebuilds tree on search; index metadata, debounce, incrementally load or virtualize rows. Keep widget operations on GUI thread.
- Coalesce progress events, lazy-load optional engines, benchmark buffer sizes (currently 256 KiB), control concurrency by CPU/disk/memory budget.
- Evaluate native 7-Zip/libarchive backends with shared security policy and explicit capabilities. Python remains orchestration layer; Rust/C++ only when profiling justifies it. Avoid unnecessary duplicate engines.
## Proposed layout
src/unboxed/{core,backends,security,services,workers,ui,themes,platforms,updater,utils}; tests/{unit,integration,security,performance,gui}; assets/{fonts,icons,branding}; docs; packaging. Introduce pyproject.toml. Migrate incrementally with compatibility entrypoints, not a big-bang rewrite.
## Benchmark plan
Record hardware, OS, backend versions, archive format, data mix, cold/warm runs, median/p95, peak RAM, output hash and throughput. Include many small files, incompressible media, large files, encrypted and solid archives. Compare against standalone native backend. Provisional targets (not measured): cold startup <1s, warm <500ms, idle RAM <100MB, search <100ms for 100k entries, throughput within 10% of native, cancellation <500ms where supported, idle CPU <1%, test 1M entries and 100GB files. Adjust targets after measuring; no performance claims without evidence.
