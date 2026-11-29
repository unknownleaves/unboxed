# Foundation and security
## P0 — protect user data
- unboxed_core.py:111–134: normalize_member strips leading slashes before validation. Validate raw names first; reject absolute/UNC/drive paths, traversal, reserved device names, ADS and ambiguous normalization. Check symlinks, hard links, junctions, reparse points and destination containment, including concurrent changes. Avoid check-then-write races using platform-safe filesystem primitives where available.
- Lines 358–397: direct wb overwrite risks truncation or deletion of existing files on error/cancel. Write unique temporary siblings, verify integrity, then atomically replace. Preserve originals on failure.
- Lines 622–641: staged moves remove existing targets first. Reject unsafe staged links and special files, avoid deletion before replacement, and record partial commits. Multi-file atomicity is not guaranteed; document rollback semantics.
- Lines 857–924: predictable .part file and pre-delete of output; use exclusive temp creation, atomic replace, and reject input/output overlap.
- Lines 545–595 and 692–727: use private randomized staging, limit disk usage, validate raw metadata and enforce containment before and after backend processing. External backend extraction should have bounded privileges and resources.
- Introduce disk preflight, configurable limits on expanded bytes, file count, nesting and compression ratio; enforce actual bytes, not just claimed metadata.
## P0 — update trust
updater.py downloads and checks package shape, then mirrors files in place. Add signed release manifest with independently trusted verification key, SHA-256 digest, size and platform validation, anti-downgrade policy, private staging, exclusive update lock, backup/rollback, and launch health check. Test interrupted updates. A hash hosted beside an unsigned package is not independent authenticity. Replace README's remote script pipe with a verifiable installer route; preserve convenience where safe.
## P1 — reliability
- CLI backend passes passwords in process arguments; evaluate secure alternatives and document residual exposure. Never log passwords.
- Treat 7-Zip warnings as partial/warning states, not unconditional success.
- Settings.save in unboxed.py writes directly; use atomic writes, schema validation, recovery and log rotation.
- Use context-managed archive handles and deterministic cleanup; test cancellation, disk-full, permission failure, corrupted archives, duplicate paths, Unicode, long paths, encrypted ZIP/7z/RAR, ZIP64 and link handling.
- Existing test_zip_password checks an unencrypted file only; add actual encrypted fixtures and wrong-password tests.
## Supply chain
Pin dependencies and build tools, verify bundled 7-Zip version and provenance, produce SBOM, scan dependencies, add security policy, choose project license with owner approval, review third-party redistribution obligations, use least-privilege CI and pin Actions by commit.
