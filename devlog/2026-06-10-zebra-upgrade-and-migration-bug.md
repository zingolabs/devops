# 2026-06-10 — Zebra 5.0.0/5.1.0 upgrade, NU6.2

## NU6.2 activation emergency

NU6.2 activates at mainnet height 3,364,600. Golden zebra on 4.4.1 was ~96 blocks away. Upgraded to 5.0.0, but the existing chain state had already forked past activation on old rules. Had to restore zebra PVC from the May 3 snapshot (pre-fork) and let it resync. Later upgraded to 5.1.0 which fixes a genesis-to-tip sync stall.

## Docker Hub multi-arch image mismatch

The `zfnd/zebra:5.0.0` tag resolves to different binaries per architecture. One variant reports `zebrad 4.0.0` instead of 5.0.0. Same issue on `4.5.3` tag. Workaround: pin the amd64 digest directly. The `5.1.0` tag also affected — pinned in ephemeral-mainnet values. Investigating root cause in a separate session.
