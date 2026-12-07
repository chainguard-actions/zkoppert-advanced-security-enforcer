<!-- markdownlint-disable -->

# Hardening Report: zkoppert--advanced-security-enforcer/v1.0.3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **zkoppert--advanced-security-enforcer/v1.0.3** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action runs.image references a mutable tag instead of a SHA digest: `image: 'docker://ghcr.io/zkoppert/advanced-security-enforcer:v1'`. Pin to an @sha256:<digest>.

Locations:

- `action.yml:7`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index faeaa27..2ffb9e7 100644
--- a/action.yml
+++ b/action.yml
@@ -4,7 +4,7 @@ author: 'zkoppert'
 description: 'A GitHub Action to check for new repositories and open pull requests in the new repositories for code scanning.'
 runs:
   using: 'docker'
-  image: 'docker://ghcr.io/zkoppert/advanced-security-enforcer:v1'
+  image: 'docker://ghcr.io/zkoppert/advanced-security-enforcer:v1@sha256:d7a0fc0a3a8732d80da177df5be460c4e4dc0e33d07c9ffaff23945c0a1cc6e7'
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

Pinned runs.image in action.yml to docker://ghcr.io/zkoppert/advanced-security-enforcer:v1@sha256:d7a0fc0a3a8732d80da177df5be460c4e4dc0e33d07c9ffaff23945c0a1cc6e7. I kept the docker:// scheme and the v1 tag in the reference. The digest came from a live registry lookup and is the same one the previous harden used, so this one edit fixes both findings.

