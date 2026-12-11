Deploy an ephemeral zebra instance using the deploy-ephemeral Argo WorkflowTemplate.

Parse the user's request to determine:
1. **What zebra to deploy** — a published tag, or a git ref (branch, tag, commit) of a zebra repo
2. **Whether to build or use a published image** — a published `zfnd/zebra` tag uses `zebra-tag`; a branch/commit/fork uses `zebra-ref` (+ `zebra-repo`)
3. **Namespace name** — derive from the ref using the naming convention below
4. **Extra options** — testnet, snapshot override, etc.

## Namespace naming convention

| Input type | Pattern | Example |
|------------|---------|---------|
| Published tag | `zebra-<version>` | `zebra-642` |
| Git ref | `zebra-<sanitized-ref>-<shorthash>` | `zebra-fix-sync-d03cde0` |
| Named purpose | `<purpose>-<shorthash>` | `bisect-1112-a4f2c01` |

Rules: no `v` prefix, DNS-1123 (lowercase + hyphens, max 63 chars).

## Steps

1. Construct the argo submit command. Always confirm with the user before running:
   ```bash
   argo submit --from workflowtemplate/deploy-ephemeral -n argo \
     -p namespace=<derived-namespace> \
     [-p zebra-tag=<tag> | -p zebra-ref=<ref> [-p zebra-repo=<url>]] \
     [additional params...]
   ```

2. Common additional params to suggest when relevant:
   - `-p network=testnet` — for testnet deploys
   - `-p zebra-snapshot=<name>` — pin a specific golden snapshot instead of the latest
   - `-p force-build=true` — rebuild a `zebra-ref` image even if it already exists

3. After submission, provide monitoring commands:
   ```bash
   argo watch -n argo <workflow-name>
   argo logs -n argo <workflow-name> --follow
   ```

## Important caveats
- `zebra-ref` overrides `zebra-tag` when both are given
- Cleanup when done: `argo submit --from workflowtemplate/cleanup-ephemeral -n argo -p namespace=<ns>`

$ARGUMENTS
What to deploy (zebra tag, branch, or commit). Optionally include qualifiers like "testnet".
