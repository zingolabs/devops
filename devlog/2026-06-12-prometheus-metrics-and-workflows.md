# 2026-06-12 — Snapshot metadata gaps, chart image hash bug

## Snapshot metadata gaps (devops#4)

The `snapshot-golden` workflow labels snapshots with metadata but the height label is always empty (metrics scrape failing). Missing state version and network upgrade labels. This caused us to deploy pre-NU6.2 snapshots with post-NU6.2 zebras that forked. Filed devops#4.

## Chart image hash bug (devops#3)

The zcash-stack chart double-prefixes `sha256:` when the values include it. Filed devops#3.
