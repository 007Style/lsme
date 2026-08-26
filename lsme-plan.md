# lsme — Plan

## Overview

Create a POSIX-compliant shell script CLI utility called `lsme` that lists all files
and symlinks in a directory that are owned by the current user. It lives at
`/Users/daneyand/Documents/Bob/lsme/` and follows the exact conventions established
by the `lsdup` project (single executable POSIX `sh` script, `set -eu`, `case`-based
argument parsing, `-h` help flag with tagline, README, LICENSE).

**Key behaviours:**
- Default target: current working directory (`$PWD`)
- Optional positional argument: a directory path to list instead
- Non-recursive by default; `-r` flag enables recursive traversal
- Lists files and symlinks only (not directories)
- Output: one full path per line (pipe-friendly)
- `-h` prints usage and tagline: `From the minds of IBM Bob & Daneyand`

---

## Sub-Tasks

---

### Sub-Task 1 — Scaffold the project directory

**Intent:** Create the `lsme/` project folder with a LICENSE file (matching `lsdup`).

**Expected Outcomes:**
- `/Users/daneyand/Documents/Bob/lsme/` exists
- `LICENSE` file present (MIT, same as `lsdup`)

**Todo List:**
1. Create directory `lsme/`
2. Copy MIT license text (year + author matching `lsdup`) into `lsme/LICENSE`

**Relevant Context:**
- [`lsdup/LICENSE`](../lsdup/LICENSE) — reference license text

**Status:** [ ] pending

---

### Sub-Task 2 — Write the `lsme` executable script

**Intent:** Implement the core POSIX shell script as a single executable file.

**Expected Outcomes:**
- `lsme/lsme` is executable (`chmod +x`)
- Running `lsme` in a directory lists only files/symlinks owned by the current user, one full path per line
- Running `lsme /some/path` targets that directory instead of `$PWD`
- `-r` flag makes the listing recursive
- `-h` prints usage and the tagline
- Unknown flags print a usage error to stderr and exit 1

**Todo List:**
1. Write shebang `#!/bin/sh` and `set -eu`
2. Add version variable at the top (`VERSION="1.0.0"`)
3. Write `usage()` function — describes synopsis, flags (`-h`, `-r`), argument, tagline
4. Write `case` statement to parse flags (`-h`, `-r`, `--`) before the positional argument
5. Resolve target directory: positional arg if given, else `$PWD`; validate it exists and is a directory
6. Build `find` command:
   - `-maxdepth 1` by default; omit when `-r` is active
   - `\( -type f -o -type l \)` to match files and symlinks only
   - `-user "$(id -un)"` to filter by current user ownership
   - Print full path with `-print`
7. Pipe `find` output through `sort` for deterministic ordering

**Relevant Context:**
- [`lsdup/lsdup`](../lsdup/lsdup) — reference for script structure, `set -eu`, `case` parsing, `find` usage, `usage()` style
- Tagline: `From the minds of IBM Bob & Daneyand`
- `id -un` is POSIX-portable for current username
- `-user` flag on `find` is POSIX-portable

**Status:** [ ] pending

---

### Sub-Task 3 — Write the README

**Intent:** Provide documentation matching the style and completeness of `lsdup/README.md`.

**Expected Outcomes:**
- `lsme/README.md` exists with: description, quick-start install snippet, usage/flags table, example output, requirements, license section, credits (tagline)

**Todo List:**
1. Write README with sections: title/tagline, description, installation (`curl` one-liner to `/usr/local/bin/lsme`), usage synopsis, flags table (`-h`, `-r`), example output, requirements (POSIX `sh`, `find`, `sort`, `id`), license, credits

**Relevant Context:**
- [`lsdup/README.md`](../lsdup/README.md) — reference for structure and style

**Status:** [ ] pending

---

## Implementation Notes

- The script must be strictly POSIX `sh` — no `bash`-isms (`[[`, `$()` is fine, arrays are not)
- Use `find … -print | sort` — no `ls` parsing
- Do not use `ls`; `find` is the correct portable primitive here
- No external dependencies beyond `find`, `sort`, `id` (all POSIX)
