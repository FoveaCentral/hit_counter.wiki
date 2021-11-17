<!-- SPDX-License-Identifier: (MIT OR CC-BY-3.0+) -->

Security is important and challenging. This document describes why we think `HitCounter` is adequately secure.

## Assurance case summary

We believe the scope for vulnerability is limited because:

* untrusted input is limited to method arguments `:hits`, `:url`, and `:style_number`

* any untrusted input is normalized and validated if persisted

Beyond the security concerns around untrusted input, any remaining vulnerabilities will pertain to the Ruby runtime itself. We address the latter concerns by:

* requiring only fully supported Ruby versions

* integrating Dependabot to [patch known vulnerabilities](https://github.com/ivanoblomov/hit_counter/pulls?q=is%3Apr+is%3Aclosed+author%3Aapp%2Fdependabot) automatically

* releasing security updates on a monthly cadence

## Help wanted!

Sadly, perfection is rare; we really want your help. If you find a vulnerability, please [file a vulnerability report](https://github.com/ivanoblomov/hit_counter/security/policy#reporting-a-vulnerability). For technical background on the code, see [Implementation](https://github.com/ivanoblomov/hit_counter/wiki/Implementation).
