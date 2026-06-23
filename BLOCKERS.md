# BLOCKERS

Atomic, independently-resolvable blockers discovered during the verify sweep.
Workflow agents consume this file in batches. Keep each entry self-contained:
an agent should be able to resolve it from the recipe alone.

**Status legend:** `OPEN` (unresolved) · `MOCKED` (test covers path via mock/skip, real
dep still unmet) · `RESOLVED` (real dependency satisfied + verified) · `WONTFIX` (out of scope, justified)

**Field template:**
```
### B-<NN> · <repo> · <short title>
- **Status:** OPEN
- **Discovered:** <sprint/wave>
- **Why blocked:** <what fails and why>
- **Resolution recipe:** <exact steps an agent can run to resolve>
- **Mock/skip in place:** <how tests currently cover this path, if any>
- **Verification:** <command that proves resolved>
```

---

<!-- Blockers are appended below by the recon + sweep waves. -->

_No blockers logged yet — Phase 1 recon will populate this._
