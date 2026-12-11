# deploy-ephemeral — Reference

`deploy-ephemeral` is the **primary way to spin up zebra test deployments** in
zingo-infra. It creates an isolated namespace, clones the golden zebra snapshot,
optionally builds zebra from source, and helm-installs zcash-stack.

**File:** `platform/argo-workflows/workflows/deploy-ephemeral.yaml`
**Namespace:** runs in `argo`; target namespace is created by the workflow itself.
**Requires:** kubeconfig context `zingo-infra`.

## Invocation

```bash
argo submit --from workflowtemplate/deploy-ephemeral -n argo \
  -p namespace=<ns> [-p zebra-tag=<tag> | -p zebra-ref=<ref>] [other params...]
```

## Image selection

1. **From git ref** (builds image): `-p zebra-ref=<ref> [-p zebra-repo=<url>]`
   - `build-zebra` builds with `zebra-features` and pushes to `zebra-registry`
   - Use `force-build=true` to rebuild even if the image exists
2. **From published tag** (skips build): `-p zebra-tag=6.4.2`
3. **Neither**: the tag pinned in the `ephemeral-values` ConfigMap

A built image takes precedence if both `zebra-ref` and `zebra-tag` are given.

## All parameters

| Parameter | Default | Purpose |
|-----------|---------|---------|
| `namespace` | (required) | Target namespace |
| `network` | `mainnet` | `mainnet` or `testnet` |
| `zebra-tag` | `""` | Published zebra image tag |
| `zebra-ref` | `""` | Git ref of `zebra-repo` to build (overrides `zebra-tag`) |
| `zebra-repo` | `https://github.com/ZcashFoundation/zebra.git` | Repo `zebra-ref` belongs to |
| `zebra-features` | `default-release-binaries` | Cargo features for the build |
| `zebra-registry` | `zingodevops/zebra` | Registry the built image is pushed to |
| `zebra-snapshot` | (auto from golden) | Override zebra snapshot name |
| `force-build` | `false` | Rebuild image even if it exists |
| `release-name` | `zebra` | Helm release name |

## Common recipes

```bash
# Published tag
argo submit --from workflowtemplate/deploy-ephemeral -n argo \
  -p namespace=zebra-642 -p zebra-tag=6.4.2

# Fork branch
argo submit --from workflowtemplate/deploy-ephemeral -n argo \
  -p namespace=zebra-fork \
  -p zebra-repo=https://github.com/nachog00/zebra.git \
  -p zebra-ref=feat/compact-block-read-v6.3.0

# Testnet
argo submit --from workflowtemplate/deploy-ephemeral -n argo \
  -p namespace=testnet-abc1234 -p network=testnet
```

## Monitoring & cleanup

```bash
# Watch workflow
argo watch -n argo <workflow-name>
argo logs -n argo <workflow-name> --follow

# Cleanup (deletes namespace + snapshots)
argo submit --from workflowtemplate/cleanup-ephemeral -n argo \
  -p namespace=<namespace>
```

## Endpoints after deploy

- **Zebra RPC:** `zebra.<ns>.svc:8232`

## Related workflows

| Template | Purpose |
|----------|---------|
| `build-zebra` | BuildKit image build (called by deploy-ephemeral) |
| `cleanup-ephemeral` | Tear down namespace + reap tailscale device |
| `snapshot-golden` | Create golden snapshots from production |

## Caveats & lessons learned

1. **Unresolved Argo template expressions** — when `build-zebra` step is skipped, `{{steps.build-zebra.outputs...}}` returns literal `{{...}}`; helm-install guards with a `case` check
2. **Golden snapshot resolution** — auto-resolves latest `zebra-*` VolumeSnapshot from `golden-<network>` namespace; override with `zebra-snapshot` if needed
3. **Helm `--wait=false`** — deploy does not block on readiness; watch the pod after the workflow completes
