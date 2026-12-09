<!-- markdownlint-disable -->

# Hardening Report: reviewdog--action-cpplint/v1.13.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **reviewdog--action-cpplint/v1.13.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed entrypoint.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/entrypoint.sh b/entrypoint.sh
index cbd07a2..9fdece6 100755
--- a/entrypoint.sh
+++ b/entrypoint.sh
@@ -7,8 +7,8 @@ fi
 
 export REVIEWDOG_GITHUB_API_TOKEN="${INPUT_GITHUB_TOKEN}"
 
-[[ -n "${INPUT_FLAGS}" ]] && set -- "$@" ${INPUT_FLAGS}
-[[ -n "${INPUT_FILTER}" ]] && set -- "$@" --filter="${INPUT_FILTER}"
+[ -n "${INPUT_FLAGS}" ] && set -- "$@" ${INPUT_FLAGS}
+[ -n "${INPUT_FILTER}" ] && set -- "$@" --filter="${INPUT_FILTER}"
 
 cpplint "$@" ${INPUT_TARGETS} 2>&1 \
     | reviewdog -efm="%f:%l: %m" -name="cpplint" -reporter="${INPUT_REPORTER}" -level="${INPUT_LEVEL}" "${INPUT_REVIEWDOG_FLAGS}"

```

Locations:

- `entrypoint.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** prior-fix

**Notes:**

Re-applied the earlier fix to entrypoint.sh. It swaps the bash-only `[[ ... ]]` tests for POSIX `[ ... ]`. The script starts with `#!/bin/sh` and runs in a python:3.15-alpine image, where sh is busybox, so the old bash syntax broke there. Upstream's unquoted ${INPUT_FLAGS} and ${INPUT_TARGETS} are unchanged, since they are meant to split into several arguments. I didn't touch the Dockerfile because it wasn't in the findings. It still pipes the reviewdog installer into sh (pinned to a commit) and uses an undigested base image tag, which a later pass could look at.

