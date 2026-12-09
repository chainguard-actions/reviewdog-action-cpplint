<!-- markdownlint-disable -->

# Hardening Report: reviewdog--action-cpplint/v1.14.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **reviewdog--action-cpplint/v1.14.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed entrypoint.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/entrypoint.sh b/entrypoint.sh
index cbd07a2..0e01fcc 100755
--- a/entrypoint.sh
+++ b/entrypoint.sh
@@ -7,8 +7,8 @@ fi
 
 export REVIEWDOG_GITHUB_API_TOKEN="${INPUT_GITHUB_TOKEN}"
 
-[[ -n "${INPUT_FLAGS}" ]] && set -- "$@" ${INPUT_FLAGS}
-[[ -n "${INPUT_FILTER}" ]] && set -- "$@" --filter="${INPUT_FILTER}"
+[ -n "${INPUT_FLAGS}" ] && set -- "$@" ${INPUT_FLAGS}
+[ -n "${INPUT_FILTER}" ] && set -- "$@" --filter="${INPUT_FILTER}"
 
 cpplint "$@" ${INPUT_TARGETS} 2>&1 \
-    | reviewdog -efm="%f:%l: %m" -name="cpplint" -reporter="${INPUT_REPORTER}" -level="${INPUT_LEVEL}" "${INPUT_REVIEWDOG_FLAGS}"
+    | reviewdog -efm="%f:%l: %m" -name="cpplint" -reporter="${INPUT_REPORTER}" -level="${INPUT_LEVEL}" ${INPUT_REVIEWDOG_FLAGS}

```

Locations:

- `entrypoint.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** prior-fix

**Notes:**

I re-applied the previous harden's patch to entrypoint.sh. First, I swapped the bash-only `[[ ]]` tests for POSIX `[ ]`, because the image is python:3.15-alpine and only has busybox /bin/sh. Second, I removed the quotes around ${INPUT_REVIEWDOG_FLAGS}. Quoted, the whole flag list reached reviewdog as one argument, and an empty value became an empty argument. Unquoted, the shell splits it into separate flags, like the unquoted ${INPUT_FLAGS} and ${INPUT_TARGETS}. Unquoted variables are split into words but never run, so this doesn't open a way to inject commands. I left action.yml and the Dockerfile alone. The Dockerfile does still pipe a downloaded install script into sh (`wget ... | sh -s --`); the URL is pinned to a fixed commit, but it's the same pattern this hardening normally removes, and it wasn't in the findings. Nothing was run or tested.

