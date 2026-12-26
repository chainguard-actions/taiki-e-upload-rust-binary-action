<!-- markdownlint-disable -->

# Hardening Report: taiki-e--upload-rust-binary-action/v1.31.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **taiki-e--upload-rust-binary-action/v1.31.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

The composite step's run: block (`bash --noprofile --norc "${GITHUB_ACTION_PATH:?}/main.sh"`) runs main.sh, and main.sh writes values built from workflow-controlled data to $GITHUB_OUTPUT without removing newlines first. `archive` starts from INPUT_ARCHIVE (inputs.archive), and the $tag placeholder is then filled in from INPUT_REF/GITHUB_REF. That value is written with `printf 'archive=%s\n' "${archive}" >>"${GITHUB_OUTPUT}"` (line 308), and again as the tar, tar-xz, zip and checksum outputs (lines 504, 516, 528, 550, 562, 574, 625). There is no `printf '%s' ... | tr -d '\n\r'` step and no random heredoc delimiter. If the value contains a newline, it can add or override step outputs such as zip, tar or sha256. Fix: set archive=$(printf '%s' "$archive" | tr -d '\n\r') before the first write to GITHUB_OUTPUT.

Locations:

- `main.sh:101`
- `main.sh:308`
- `main.sh:504`
- `main.sh:516`
- `main.sh:528`
- `main.sh:550`
- `main.sh:562`
- `main.sh:574`
- `main.sh:625`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

main.sh: after the $bin/$target/$tag placeholders are filled in, `archive` now has its CR and LF characters removed (archive="${archive//[$'\r\n']/}"). This happens before the first write to GITHUB_OUTPUT. Every output built from archive (archive, tar, tar-xz, zip, checksum) now gets the cleaned value. I used bash parameter expansion, which does the same job as the suggested printf | tr pipeline without a command substitution, so a failure can't be masked under set -e. The archive file name is also cleaned. That only changes behaviour when the name contains a newline, which no real name would. I haven't run the script.

