<div align="center">

# 🗂️ lsme

### *"From the minds of IBM Bob & Daneyand..."*

**List the files that belong to you — nothing more, nothing less.**

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Linux%20%7C%20BSD-lightgrey)
![License](https://img.shields.io/badge/license-MIT-green)
![POSIX](https://img.shields.io/badge/shell-POSIX%20sh-orange)

</div>

---

## ✨ What is lsme?

`lsme` is a tiny, fast, zero-dependency POSIX shell utility that answers one simple question:

> **"Which files in this directory are mine?"**

Give it a directory (or let it default to the current one), and it prints every regular file and symlink owned by your user account — sorted, clean, and pipe-friendly. That's all it does. No bloat. No surprises.

---

## ⚡ Quick Install

Copy `lsme` to anywhere on your `$PATH`:

```sh
# from this repo
cp lsme /usr/local/bin/lsme
chmod +x /usr/local/bin/lsme
```

Or grab it directly:

```sh
curl -fsSL https://raw.githubusercontent.com/daneyand/lsme/main/lsme \
  -o /usr/local/bin/lsme && chmod +x /usr/local/bin/lsme
```

---

## 🛠️ Usage

```
lsme [-h] [-r] [DIR]
```

| Argument / Flag | Description |
|---|---|
| `DIR` | Directory to inspect. Defaults to the current directory if omitted. |
| `-r` | Recurse into all subdirectories. |
| `-h` | Show help and exit. |

---

## 📋 Examples

**List files you own in the current directory:**
```sh
lsme
```
```
/Users/dana/projects/myapp/.env
/Users/dana/projects/myapp/main.go
/Users/dana/projects/myapp/README.md
```

**List files you own in a specific directory:**
```sh
lsme ~/Documents
```
```
/Users/dana/Documents/notes.txt
/Users/dana/Documents/resume.pdf
```

**Recursively find all your files under `/var/log`:**
```sh
lsme -r /var/log
```
```
/var/log/com.apple.xpc.launchd/launchd.log
/var/log/system.log
```

**Pipe into other tools:**
```sh
# Count how many files you own in a directory
lsme ~/Downloads | wc -l

# Find your largest files
lsme -r ~ | xargs du -sh 2>/dev/null | sort -rh | head -10

# Search your owned files for a pattern
lsme -r /etc | xargs grep -l "myusername" 2>/dev/null
```

---

## 🔍 How It Works

`lsme` is a single, self-contained POSIX `sh` script with no external dependencies beyond the standard POSIX utilities every Unix-like system already ships with.

```
lsme [DIR]
    │
    ├─ resolve target directory (arg or $PWD)
    │
    ├─ find … -maxdepth 1 (or unlimited with -r)
    │         -type f  OR  -type l          ← files and symlinks only
    │         -user "$(id -un)"             ← owned by current user
    │         -print
    │
    └─ sort                                 ← deterministic, pipe-friendly output
```

- **No `ls` parsing** — `find` is the correct POSIX primitive
- **`id -un`** — portable way to get the current username on any POSIX system
- **`-user`** on `find` — POSIX-standard ownership filter
- **`set -eu`** — exits immediately on any error or unset variable

---

## 📦 Requirements

| Tool | Purpose | Available on |
|---|---|---|
| `sh` | POSIX shell | macOS, Linux, BSD, everywhere |
| `find` | File discovery and filtering | POSIX standard |
| `sort` | Deterministic output ordering | POSIX standard |
| `id` | Resolve current username | POSIX standard |

No package manager. No runtime. No compilation. Just copy and run.

---

## 🧪 Testing

```sh
# Help output
lsme -h

# Current directory (non-recursive)
lsme

# Specific directory
lsme /tmp

# Recursive
lsme -r ~/Documents

# Unknown flag should print error to stderr and exit 1
lsme -z; echo "exit: $?"

# Non-existent directory should print error to stderr and exit 1
lsme /does/not/exist; echo "exit: $?"
```

---

## 📁 Project Structure

```
lsme/
├── lsme          ← the executable (single file, POSIX sh)
├── LICENSE       ← MIT
└── README.md     ← you are here
```

---

## 🔗 See Also

| Tool | What it does |
|---|---|
| [`lsnotme`](https://github.com/007Style/lsnotme) | List files **not** owned by the current user |
| [`lswho`](https://github.com/007Style/lswho) | Show the unique set of **all owners** in a directory |
| [`lsyou`](https://github.com/007Style/lsyou) | List files owned by **a named user** |
| [`lsdup`](https://github.com/007Style/lsdup) | Find duplicate files, reclaim your disk |

---

## 📄 License

MIT © 2025 Daneyand. See [LICENSE](LICENSE).

---

<div align="center">

*From the minds of IBM Bob & Daneyand...*

</div>
