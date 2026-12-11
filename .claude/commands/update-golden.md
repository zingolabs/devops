Update golden namespace deployments to the latest compatible zebra release.

Golden deployments (`golden-mainnet`, `golden-testnet`) are the source of truth for
ephemeral deploy snapshots. They must track recent releases, but upgrades are not
risk-free — NU upgrades can fork, and multi-arch image tags can resolve to wrong binaries.

## Version pinning files (GitOps)

- `clusters/production/values/golden-mainnet.yaml` — zebra.image.tag
- `clusters/production/values/golden-testnet.yaml` — same structure

Changes here are synced by ArgoCD automatically.

## Steps

### 1. Check current golden versions

```bash
grep -A2 "tag:" clusters/production/values/golden-mainnet.yaml
grep -A2 "tag:" clusters/production/values/golden-testnet.yaml
```

### 2. Check latest available releases

```bash
gh release list -R ZcashFoundation/zebra --limit 5
```

### 3. Assess compatibility

Before upgrading, check these known compatibility constraints:

**Hard constraints:**
- NU (Network Upgrade) boundaries: zebra must support the current network rules.
  Upgrading zebra across an NU activation on existing state can fork (happened with NU6.2 + 4.4.1).

**Soft constraints:**
- Multi-arch image mismatch: some zebra tags (5.0.0, 5.1.0) resolved to wrong binaries on
  non-amd64. If the node is amd64-only this doesn't matter.

**Recommended: test in ephemeral first:**
```bash
# Deploy the candidate version in an ephemeral namespace
argo submit --from workflowtemplate/deploy-ephemeral -n argo \
  -p namespace=golden-test-<version> \
  -p zebra-tag=<new-zebra-tag>
```

Watch for:
- Clean startup (no crashloop — config field mismatches often surface here)
- No unknown/deprecated config warnings in logs
- Sync progress (should start advancing blocks)

### 4. Update values and commit

After verifying compatibility:

```bash
# Edit the values files
# clusters/production/values/golden-mainnet.yaml
# clusters/production/values/golden-testnet.yaml
```

Commit message style:
```
Bump golden deploys: zebra <new> (was <old>)
```

### 5. Monitor ArgoCD sync

After push, ArgoCD will detect the drift and sync. The StatefulSet will rolling-restart.

```bash
kubectl logs -n golden-mainnet -l app=zebra -f --context zingo-infra
```

### 6. Create fresh golden snapshots

Once the upgraded golden deploys are fully synced and healthy:

```bash
# Mainnet
argo submit --from workflowtemplate/snapshot-golden -n argo

# Testnet
argo submit --from workflowtemplate/snapshot-golden -n argo \
  -p network=testnet -p namespace=golden-testnet
```

New ephemeral deploys will auto-resolve these fresh snapshots.

## Important notes

- All changes go through git — never `kubectl set image` on golden (ArgoCD will revert it)
- Testnet is a good canary — upgrade testnet first, wait a day, then mainnet
- Remind user to update the devlog with the upgrade decision and any findings

$ARGUMENTS
Optional: specific version to upgrade to (e.g. "zebra 5.2.0"), or "check" to just show current state and available upgrades.
