<!-- markdownlint-disable -->

# Hardening Report: anishathalye--proof-html/v2.2.5

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **anishathalye--proof-html/v2.2.5** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The docker action's runs.image uses a changeable tag instead of a SHA digest: `image: docker://anishathalye/proof-html:2.2.5`. Anyone who can push to that tag can change the image the action runs. Pin it to a digest, e.g. `docker://anishathalye/proof-html@sha256:<digest> # 2.2.5`.

Locations:

- `action.yml:67`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 5108047..9033527 100644
--- a/action.yml
+++ b/action.yml
@@ -66,7 +66,7 @@ inputs:
 
 runs:
   using: docker
-  image: docker://anishathalye/proof-html:2.2.5
+  image: docker://anishathalye/proof-html:2.2.5@sha256:4659086c07e94aaa9e93d7793fed323ffb575839db37b5bff3e8a59b2ec83c97
 
 branding:
   icon: check-square

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://anishathalye/proof-html:2.2.5@sha256:4659086c07e94aaa9e93d7793fed323ffb575839db37b5bff3e8a59b2ec83c97 (digest resolved via registry, matches prior harden), keeping docker:// scheme and tag inline.

