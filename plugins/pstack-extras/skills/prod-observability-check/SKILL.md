---
name: prod-observability-check
description: Use before claiming a first production release is ready, and when shipping a new critical async or external path such as webhooks, outbound sends, payments, or background jobs. Release-ready needs runtime crash and error tracking with personal data and secrets scrubbed, proven by one captured test error, and a silent-failure health check for those flows, proven by running it once. Cite both proofs in the PR or release report.
---

# Prod observability check

Apply this before you claim that a first production release is ready, and when you ship a new critical async or external path, such as webhooks, outbound sends, payments, or background jobs.

Before you claim release-ready, both of these must be in place:

1. **Runtime crash and error tracking**, wired so personal data and secrets are scrubbed. Prove it by triggering one test error, then confirming it was captured with the sensitive fields scrubbed.
2. **A silent-failure health check** that covers the critical async and external flows. Prove it by running or triggering the check once, then confirming that it detects a failure.

Cite both proofs, the captured test error and the health-check output, in the PR or release report. "Monitoring looks fine" is not a pass.

Which vendor to use, where alerts go, and the scrubbing rules stay in each repo.
