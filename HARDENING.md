<!-- markdownlint-disable -->

# Hardening Report: zkoppert--advanced-security-enforcer/v2.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **zkoppert--advanced-security-enforcer/v2.0.0** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml runs.image points to a mutable tag, not a SHA digest: `image: 'docker://ghcr.io/zkoppert/advanced-security-enforcer:v1'`. Pin it as ghcr.io/zkoppert/advanced-security-enforcer@sha256:<digest> # v1.

Locations:

- `action.yml:8`

### unpinned-uses (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. Root codeql.yml references actions/checkout@v2, github/codeql-action/init@v1, github/codeql-action/autobuild@v1, and github/codeql-action/analyze@v1 — all mutable tags instead of full 40-character commit SHAs.

Locations:

- `codeql.yml:18`
- `codeql.yml:22`
- `codeql.yml:27`
- `codeql.yml:31`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 96853ab..ec55ffc 100644
--- a/action.yml
+++ b/action.yml
@@ -5,7 +5,7 @@ description: 'A GitHub Action to check for new repositories and open pull
   requests in the new repositories for code scanning.'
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

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed codeql.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/codeql.yml b/codeql.yml
index a84add7..607a23a 100644
--- a/codeql.yml
+++ b/codeql.yml
@@ -17,11 +17,11 @@ jobs:
 
     steps:
       - name: Checkout repository
-        uses: actions/checkout@v2
+        uses: actions/checkout@0717577d45739eb3c851188b29f50ed6c0b2194e # v2
 
       # Initializes the CodeQL tools for scanning.
       - name: Initialize CodeQL
-        uses: github/codeql-action/init@v1
+        uses: github/codeql-action/init@231aa2c8a89117b126725a0e11897209b7118144 # v1
       # If you wish to specify custom queries,
       # you can do so here or in a config file.
       # By default, queries listed here will
@@ -35,7 +35,7 @@ jobs:
       # If this step fails,
       # then you should remove it and run the build manually (see below)
       - name: Autobuild
-        uses: github/codeql-action/autobuild@v1
+        uses: github/codeql-action/autobuild@231aa2c8a89117b126725a0e11897209b7118144 # v1
 
       # ℹ️ Command-line programs to run using the OS shell.
       # 📚 https://git.io/JvXDl
@@ -50,4 +50,4 @@ jobs:
       #   make release
 
       - name: Perform CodeQL Analysis
-        uses: github/codeql-action/analyze@v1
+        uses: github/codeql-action/analyze@231aa2c8a89117b126725a0e11897209b7118144 # v1

```

Locations:

- `codeql.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned the action.yml runs.image to docker://ghcr.io/zkoppert/advanced-security-enforcer:v1@sha256:d7a0fc0a3a8732d80da177df5be460c4e4dc0e33d07c9ffaff23945c0a1cc6e7, which keeps the docker:// scheme and the tag. In codeql.yml, pinned actions/checkout@v2 to 0717577d45739eb3c851188b29f50ed6c0b2194e and github/codeql-action init, autobuild and analyze @v1 to 231aa2c8a89117b126725a0e11897209b7118144, with the tag kept as a comment. I looked up each digest and SHA, and they match the previous harden's patch. Nothing was tested.

