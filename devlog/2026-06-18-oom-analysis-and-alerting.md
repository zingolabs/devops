# 2026-06-18 — Golden updates, alerting infra

## Golden deployment updates

Bumped both golden deploys via GitOps:
- golden-mainnet: zebra 5.1.0 → 5.2.0
- golden-testnet: zebra default → 5.2.0

## Alerting infrastructure (in progress)

Scaffolded Signal-based alerting:
- **signal-bridge** platform component: signal-cli-rest-api + alertmanager-webhook-signal
- **sealed-secrets** controller for encrypting phone numbers (public repo)
- Alertmanager route config → Signal webhook

Blocked on JMP.chat phone number registration. Using XMPP (profanity + xmpp.is) to get a virtual number via Cheogram without PII.
