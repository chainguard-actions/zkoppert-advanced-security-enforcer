<!-- markdownlint-disable -->

# Hardening Report: zkoppert--advanced-security-enforcer/v2.0.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **zkoppert--advanced-security-enforcer/v2.0.1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml is a Docker action whose runs.image points to a mutable tag, not a SHA digest: `image: 'docker://ghcr.io/zkoppert/advanced-security-enforcer:v2'`. Whoever controls that registry tag can change the image the action runs. Pin it to a digest instead, e.g. `docker://ghcr.io/zkoppert/advanced-security-enforcer@sha256:<digest> # v2`.

Locations:

- `action.yml:8`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index b1903eb..83a0105 100644
--- a/action.yml
+++ b/action.yml
@@ -5,7 +5,7 @@ description: 'A GitHub Action to check for new repositories and open pull
   requests in the new repositories for code scanning.'
 runs:
   using: 'docker'
-  image: 'docker://ghcr.io/zkoppert/advanced-security-enforcer:v2'
+  image: 'docker://ghcr.io/zkoppert/advanced-security-enforcer:v2@sha256:e6f11a95d12568a3183a5dbbaec6ca33930aa946a9f73af1086d47b47f641ae7'
 branding:
   icon: 'check-square'
   color: 'white'

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image in action.yml to docker://ghcr.io/zkoppert/advanced-security-enforcer:v2@sha256:e6f11a95d12568a3183a5dbbaec6ca33930aa946a9f73af1086d47b47f641ae7. The digest came from a registry lookup and matches the one the previous harden used. The docker:// scheme and the v2 tag are kept inline.

