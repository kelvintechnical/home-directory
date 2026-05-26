# Lab: What Is the `/home` Directory?

- **Series:** linux-ops-mastery — Linux Filesystem Hierarchy Standard
- **Subjects covered:** Purpose of `/home` under FHS 3.0, one subdirectory per regular user, default permissions (`700` or `750`), how `/etc/passwd` points at it, dotfiles (`.bashrc`, `.ssh/`, `.config/`), `du` vs `df` (real on-disk usage vs filesystem free space), quotas concept, orphaned home directories without a matching passwd entry
- **Career arcs covered:** RHCSA (`useradd` and home creation), RHCE (Ansible `user` module + `home`), SRE (disk-pressure incidents almost always start in `/home`), DevOps (CI runners and service accounts deliberately get nologin shells and no `/home`), AI/MLOps (per-user conda envs and datasets bloat `/home` fast)
- **Prerequisite:** Basic `ls`, `cd`, `cat`, shell on RHEL 9 / Rocky 9 / Ubuntu
- **Time Estimate:** 20 to 35 minutes
- **Difficulty arc:** Task 1 inspect · 2–3 inventory + read · 4–5 demonstrate purpose · 6 capstone audit

---

## Objective

Move from "I `cd ~` and never think about it" to a structural understanding of **how `/home` is organized, who owns each subtree, and what lives inside a typical user directory**. By the end of this lab you can enumerate every user that has a home directory on this host, verify the directory's permission mode against the security policy, inventory the typical dotfiles, measure disk usage with `du` (and explain why it differs from `df`), and detect **orphaned** home directories — folders left behind by users that no longer exist in `/etc/passwd`.

You will also see why a multi-user RHEL 9 host nearly always mounts `/home` as a **separate filesystem** — independent quotas, independent backups, and independent failure modes from the root filesystem.

*The capstone is the audit prompt: total the disk usage of every home directory, cross-check each home against `/etc/passwd`, and report any orphaned homes alongside their byte counts.*

---

## Concept: Why `/home` Exists

`/home` exists to separate **user data** from **system files**. The FHS reserves it for "regular users' home directories" — one subdirectory per account, named after the login. The system itself never reads anything from `/home` at boot, which is exactly why `/home` can live on a different disk, be mounted late, or be temporarily unavailable without making the host unbootable.

```
   ┌────────────────────────────────────────────────────────────┐
   │  /  (root filesystem — must boot)                           │
   ├────────────────────────────────────────────────────────────┤
   │  /etc, /usr, /var, /lib — system files                      │
   ├────────────────────────────────────────────────────────────┤
   │  /home   ← USER DATA (can be a separate mount)              │
   │     ├── alice/   (owned alice:alice mode 700)               │
   │     ├── bob/     (owned bob:bob   mode 700)                 │
   │     └── carol/   (owned carol:carol mode 700)               │
   └────────────────────────────────────────────────────────────┘

   /home is the ONE FHS directory whose contents are not deterministic
   across two installs — it is shaped entirely by the human accounts
   that live on the box.
```

> **Why this matters:** Backups, quotas, encryption, and SELinux user contexts are all calibrated against `/home`. Knowing the directory's layout and conventions is the foundation of every multi-user policy.

---

## 📜 Why `/home` Exists — The Story

In Unix Version 1 (1971), there were no per-user home directories — every login dropped you into a shared workspace under `/usr`. As the system grew to support multiple developers at Bell Labs, the practice of giving each user a personal subdirectory emerged. By **Sixth Edition Unix (1975)** these directories were collected under `/usr` (e.g., `/usr/ken`, `/usr/dmr`), and the `passwd` file recorded each user's home path.

The split into a dedicated `/home` came with **BSD 4.2 (1983)** and the rise of larger time-sharing systems. `/usr` was becoming a place for **shared programs**; mixing user data into the same directory made backups, NFS exports, and quotas difficult. Berkeley moved user homes to `/home` and the convention spread.

The **Filesystem Hierarchy Standard (FHS)** formalized `/home` as **optional and user-defined**. The standard explicitly says **no program may rely on `/home/$USER` existing at any specific path** — programs must read `getpwuid(3)` (which on RHEL reads `/etc/passwd`) to find a user's actual home. This matters because **root's home is `/root`, not `/home/root`** — a fact every junior admin discovers eventually.

In modern RHEL 9, `/home` is conventionally mounted as a separate XFS filesystem with `nodev` and (for hardened builds) `nosuid` flags. Cloud images often skip the separate mount to save disk slices. NFS-mounted `/home` is still common in academic and HPC environments — the same homes follow you across cluster nodes.

> **The point of the story:** `/home` is the **only** directory whose name and contents reflect the **humans** using the machine, not the **software** running on it.

---

## 👪 The `/home` Family — Who Lives There

### Top-level structure

| Path | Owner | Mode | Notes |
|---|---|---|---|
| `/home` | `root:root` | `0755` | The parent — never owned by a user |
| `/home/USER` | `USER:USER` | `0700` (RHEL 9 default) | Restrictive by default since RHEL 6 |
| `/home/USER` | `USER:USER` | `0750` | Used when group needs read access |
| `/home/USER` | `USER:USER` | `0711` | Rare, only when other users must traverse but not list |

### Canonical dotfile inventory inside a user home

| File / Dir | Role | Created by |
|---|---|---|
| `.bash_history` | Last N commands typed | bash on exit |
| `.bash_logout` | Runs on interactive shell exit | `/etc/skel/` |
| `.bash_profile` | Runs on login shell | `/etc/skel/` |
| `.bashrc` | Runs on every interactive shell | `/etc/skel/` |
| `.ssh/` | Per-user SSH keys, known_hosts, config | `ssh-keygen`, manual |
| `.config/` | Modern XDG-spec app configs | Various apps |
| `.cache/` | Disposable cache data | Various apps |
| `.local/share/` | App data (XDG) | Various apps |
| `.gnupg/` | GPG keyring | `gpg --gen-key` |
| `Desktop/`, `Documents/`, `Downloads/` | XDG user dirs | `xdg-user-dirs-update` |

### Disk-usage tools

| Tool | What it measures | When to use |
|---|---|---|
| `du -sh /home/USER` | Sum of file sizes under that user's home | Per-user accounting |
| `du -sh /home/*` | Same, one line per user | Identify top consumers |
| `df -h /home` | Filesystem-level free space | Capacity planning |
| `quota -u USER` | Per-user soft/hard limits (requires quotas enabled) | Enforcement |
| `xfs_quota -x` | XFS-native quota interface | RHEL 9 default fs |

> **The point of the family tree:** Every regular user gets the same skeleton (copied from `/etc/skel/`) and then diverges. The skeleton is policy; the divergence is the user.

---

## 🔬 The Anatomy of `ls -la /home/USER` — In One Diagram

```
$ ls -la /home/alice
total 40
drwx------.  4 alice alice  4096 Mar 17 09:14 .
drwxr-xr-x.  4 root  root   4096 Mar 12 10:02 ..
-rw-------.  1 alice alice   312 Mar 17 09:00 .bash_history
-rw-r--r--.  1 alice alice    18 Jul  5  2024 .bash_logout
-rw-r--r--.  1 alice alice   141 Jul  5  2024 .bash_profile
-rw-r--r--.  1 alice alice   492 Jul  5  2024 .bashrc
drwx------.  2 alice alice    47 Mar 17 09:14 .ssh
drwxr-xr-x.  3 alice alice    19 Mar 12 10:02 .config
  │            │      │      │            │
  │            │      │      │            └─ Filename — dot prefix hides from `ls` without -a
  │            │      │      └─ Last modification time
  │            │      └─ Size in bytes
  │            └─ Group owner (matches USER per RHEL useradd default UPG policy)
  └─ Mode — note 700 on the home root and on .ssh; 600 on .bash_history.

How /etc/passwd anchors this layout:
  alice:x:1001:1001::/home/alice:/bin/bash
            │     │   │           │
            │     │   │           └─ Login shell
            │     │   └─ Home path (login() chdir's here on login)
            │     └─ Primary GID
            └─ UID — ownership of files matches this number, NOT the name
```

> **Reading rule:** `/home/USER` must be **owned by USER** with mode **700** (RHEL default) for SSH key auth and per-user privacy to work. Anything else needs justification.

---

## 📚 `/home` Reference Table

| Task | Command | Notes |
|---|---|---|
| List homes | `ls /home` | Should show one dir per regular user |
| Check ownership | `stat -c '%U:%G %a' /home/*` | Audit `USER:USER 700` |
| Find user's real home | `getent passwd USER \| cut -d: -f6` | Reads NSS, not raw passwd |
| Total home usage | `du -sh /home` | Single number for the whole `/home` |
| Per-user usage | `du -sh /home/* 2>/dev/null` | One line per home |
| Filesystem free | `df -h /home` | Capacity vs `du` reality |
| Skeleton contents | `ls -la /etc/skel/` | Copied on `useradd -m` |
| New user with home | `sudo useradd -m -s /bin/bash USER` | `-m` creates `/home/USER` |
| Lock home creation | `useradd -M USER` | No home created |
| Fix ownership | `sudo chown -R USER:USER /home/USER` | Reset after a bad copy |

> **Rule one of `/home`:** Permissions matter more than disk space. A `chmod 755 /home/USER` quietly grants every other user the ability to read its contents.

---

## 🎯 Career Pathway Sidebar

| Level | Why this lab matters |
|---|---|
| **RHCSA candidate** | EX200 tasks routinely create users with specific UID/GID/home/shell. Knowing `/home` defaults shortens every answer. |
| **RHCE candidate** | Ansible `user` module's `home`, `create_home`, and `move_home` directly map to this layout. |
| **SRE / Platform** | Disk-pressure incidents on shared hosts almost always start with one user's `~/.cache/` or `~/Downloads/`. |
| **DevOps** | CI runners and service accounts deliberately use `nologin` shells and `/var/lib/SERVICE` instead of `/home`. |
| **AI / MLOps** | A `conda` env per user can be 5–10 GB; `/home` capacity planning is real work. |

---

## 🔧 The 6 Tasks

> Six inspection phases that build the **enter → enumerate → audit → measure → cross-check → audit** habit for `/home`.

---

### Task 1 — Inspect `/home` and confirm one subdirectory per regular user

**Purpose:** Snapshot what `/home` looks like on this host — how many homes exist, and what the top-level metadata is.

```bash
ls /home
echo "---"
ls -la /home
echo "---"
ls /home | wc -l
echo "---"
stat -c '%U:%G %a %n' /home
```

**Human-Readable Breakdown:** List `/home`, then list it with metadata so you can see ownership and mode of each home directory, then count entries, then confirm `/home` itself is owned by `root:root` mode `0755`.

**Reading it left to right:** `ls /home` enumerates each user's subdirectory. `ls -la /home` adds `-l` (long form) and `-a` (include hidden) — though there should be no hidden entries directly inside `/home`. `wc -l` counts. `stat -c FORMAT` prints owner, group, octal mode, and name.

**The story:** On a fresh RHEL 9 install with no user accounts you will see an **empty** `/home`. As soon as `useradd -m alice` runs, `/home/alice` appears. The directory is shaped entirely by `useradd`/`userdel` history.

**Expected output:**

```text
alice
bob
carol
---
total 12
drwxr-xr-x.  5 root  root   4096 Mar 17 09:14 .
dr-xr-xr-x. 20 root  root   4096 Mar 12 10:02 ..
drwx------.  4 alice alice  4096 Mar 17 09:14 alice
drwx------.  3 bob   bob    4096 Mar 12 10:02 bob
drwx------.  3 carol carol  4096 Mar 12 10:02 carol
---
3
---
root:root 755 /home
```

**Switches**

| Token | Meaning |
|---|---|
| `ls /home` | Top-level enumeration |
| `ls -la` | Long format + hidden entries |
| `stat -c '%U:%G %a %n'` | Owner, group, octal mode, name |
| `wc -l` | Line count |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `/home` is empty | No user accounts created with `-m` yet — try `getent passwd \| awk -F: '$3>=1000'` |
| Directories owned by `root` | Created without `-m`/`-d`; reset with `chown` |
| `/home` mode is `0700` | Locked down — admin chose this, may break NFS export |

---

### Task 2 — List users with home directories and verify they match `/etc/passwd`

**Purpose:** Confirm that every directory under `/home` corresponds to a real user in `/etc/passwd` — the foundation of orphaned-home detection.

```bash
getent passwd | awk -F: '$3>=1000 && $7!~/nologin|false/ {print $1, $3, $6, $7}'
echo "---"
getent passwd | awk -F: '$6 ~ /^\/home\// {print $6}'
echo "---"
ls -d /home/*/
echo "---"
diff <(getent passwd | awk -F: '$6 ~ /^\/home\// {print $6}' | sort) \
     <(ls -d /home/*/ | sed 's:/$::' | sort) || true
```

**Human-Readable Breakdown:** Enumerate regular users (UID ≥ 1000, real shell), list the home paths declared in `/etc/passwd`, list directories that physically exist under `/home`, then `diff` the two lists.

**Reading it left to right:** `getent passwd` is the NSS-aware way to read accounts (catches LDAP/SSSD too). `awk -F:` splits on colon. `$3>=1000` is the RHEL convention for regular users. `$7!~/nologin|false/` excludes locked accounts. `diff <(A) <(B)` uses process substitution to compare two command outputs.

**The story:** When the `diff` is empty, every home matches a real user — the host is **consistent**. When it shows lines prefixed with `<`, you have users in `passwd` with no home directory. When it shows lines prefixed with `>`, you have orphans (the capstone hunts these).

**Expected output:**

```text
alice 1001 /home/alice /bin/bash
bob 1002 /home/bob /bin/bash
carol 1003 /home/carol /bin/bash
---
/home/alice
/home/bob
/home/carol
---
/home/alice/
/home/bob/
/home/carol/
---
(no diff output — lists are identical)
```

**Switches**

| Token | Meaning |
|---|---|
| `getent passwd` | NSS-aware account dump |
| `awk -F:` | Colon-separated fields |
| `$3>=1000` | Regular-user UID range on RHEL |
| `<(cmd)` | Bash process substitution |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Users present but no home | Created with `useradd -M`; either accept or `mkhomedir_helper USER` |
| Diff shows orphaned dirs | Capstone task 6 audits these |
| `getent` misses LDAP users | Make sure `sssd` is running on hosts that use it |

---

### Task 3 — Inspect the permission model: `0700` vs `0750`

**Purpose:** Examine the access model on each home, see exactly which other users can read it, and understand the trade-off between privacy and shared collaboration.

```bash
stat -c '%U:%G %a %n' /home/*
echo "---"
ls -ld /home/*/
echo "---"
echo "Can 'alice' read 'bob' home (default mode 700)?"
sudo -u alice ls /home/bob 2>&1 | head -n 1
echo "---"
sudo chmod 750 /home/bob
sudo -u alice ls /home/bob 2>&1 | head -n 1
echo "(Note: alice still cannot read unless she is in bob's group.)"
sudo chmod 700 /home/bob
```

**Human-Readable Breakdown:** Print mode and ownership for every home, do a long listing on each, then demonstrate that `alice` cannot read `bob`'s home when it is mode `700`. Temporarily switch to `750` and observe — `alice` still cannot read unless she is in `bob`'s group. Restore to `700`.

**Reading it left to right:** Mode `700` = owner read/write/execute, group nothing, others nothing. Mode `750` = owner full, group read+execute, others nothing. `sudo -u alice` runs the command as `alice`. The failure message is `ls: cannot open directory '/home/bob': Permission denied`.

**The story:** RHEL switched the `useradd` default from `0755` (RHEL 5 era) to `0700` (RHEL 6+). The change cut a class of accidental information-disclosure bugs in half. The cost: you cannot trivially share a file with another user by `cp`-ing it into their home — you need group membership or a real share dir like `/srv/`.

**Expected output:**

```text
alice:alice 700 /home/alice
bob:bob 700 /home/bob
carol:carol 700 /home/carol
---
drwx------. 4 alice alice 4096 Mar 17 09:14 /home/alice/
drwx------. 3 bob   bob   4096 Mar 12 10:02 /home/bob/
drwx------. 3 carol carol 4096 Mar 12 10:02 /home/carol/
---
Can 'alice' read 'bob' home (default mode 700)?
ls: cannot open directory '/home/bob': Permission denied
---
ls: cannot open directory '/home/bob': Permission denied
(Note: alice still cannot read unless she is in bob's group.)
```

**Switches**

| Token | Meaning |
|---|---|
| `stat -c '%U:%G %a %n'` | Owner, group, octal mode, name |
| `sudo -u USER` | Run as USER |
| `chmod 700` | Owner-only access |
| `chmod 750` | Owner + group access |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Default home mode is 755 | Edit `/etc/login.defs` `HOME_MODE 0700` and `UMASK 077` |
| `sudo -u` says "user does not exist" | Pick a real account from `getent passwd` |
| SELinux blocks the listing | Re-check context with `ls -Z /home/USER` (lab 6 of this series) |

---

### Task 4 — Inventory dotfiles in a representative home

**Purpose:** See what a default user home actually contains right after `useradd -m`, and what the `/etc/skel/` skeleton placed there.

```bash
ls -la /etc/skel/
echo "---"
sudo ls -la /home/alice
echo "---"
sudo find /home/alice -maxdepth 2 -name '.*' -printf '%p\n' | head -n 20
echo "---"
sudo cat /home/alice/.bashrc | head -n 15
```

**Human-Readable Breakdown:** Show the skeleton directory that `useradd -m` copies, list all visible (including hidden) entries in `alice`'s home, find dotfiles up to two levels deep, then peek at the first 15 lines of `.bashrc`.

**Reading it left to right:** `/etc/skel/` is RHEL's "new user template." Anything added there appears in every subsequent `/home/NEW_USER`. `find -maxdepth 2 -name '.*'` finds dot-prefixed entries. `head -n 15` truncates.

**The story:** Skeleton files are the **first chance to set policy**. Adding `.ssh/authorized_keys` to `/etc/skel/` distributes a key to every new user. Adding `.bashrc` exports there sets shell behavior. This is the lowest-friction policy injection point on a multi-user host.

**Expected output:**

```text
total 24
drwxr-xr-x.  3 root root  78 Jul  5  2024 .
drwxr-xr-x. 80 root root 8192 Mar 12 10:02 ..
-rw-r--r--.  1 root root  18 Jul  5  2024 .bash_logout
-rw-r--r--.  1 root root 141 Jul  5  2024 .bash_profile
-rw-r--r--.  1 root root 492 Jul  5  2024 .bashrc
drwxr-xr-x.  4 root root  37 Jul  5  2024 .mozilla
---
total 40
drwx------. 4 alice alice 4096 Mar 17 09:14 .
drwxr-xr-x. 5 root  root  4096 Mar 12 10:02 ..
-rw-------. 1 alice alice  312 Mar 17 09:00 .bash_history
-rw-r--r--. 1 alice alice   18 Jul  5  2024 .bash_logout
-rw-r--r--. 1 alice alice  141 Jul  5  2024 .bash_profile
-rw-r--r--. 1 alice alice  492 Jul  5  2024 .bashrc
drwxr-xr-x. 3 alice alice   19 Mar 12 10:02 .config
drwx------. 2 alice alice   47 Mar 17 09:14 .ssh
---
/home/alice/.bash_history
/home/alice/.bash_logout
/home/alice/.bash_profile
/home/alice/.bashrc
/home/alice/.config
/home/alice/.ssh
/home/alice/.ssh/authorized_keys
/home/alice/.ssh/known_hosts
---
# .bashrc

# Source global definitions
if [ -f /etc/bashrc ]; then
        . /etc/bashrc
fi

# User specific environment
PATH="$HOME/.local/bin:$HOME/.local/sbin:$PATH"
export PATH
```

**Switches**

| Token | Meaning |
|---|---|
| `/etc/skel/` | New-user skeleton dir |
| `ls -la` | Long, including hidden |
| `find -maxdepth 2` | Limit recursion depth |
| `-name '.*'` | Match dotfiles |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `.bashrc` missing | Skeleton was empty when user was created — copy from `/etc/skel/` |
| `.ssh` mode is not 700 | `chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys` |
| Hidden file you do not recognize | `lsof` it to find the owning process |

---

### Task 5 — Measure disk usage: `du` vs `df`

**Purpose:** Use `du` to measure per-user disk consumption and `df` to measure filesystem-level capacity, and understand why those numbers can disagree.

```bash
df -h /home
echo "---"
sudo du -sh /home/* 2>/dev/null | sort -h
echo "---"
sudo du -sh /home/* 2>/dev/null | awk '{ sum+=$1; print } END { print "TOTAL (rough):", sum }'
echo "---"
sudo du -shc --max-depth=1 /home 2>/dev/null | tail -n 1
echo "---"
echo "Why du and df can disagree:"
echo "  - df sees blocks USED; du sees blocks REFERENCED by files."
echo "  - Deleted-but-open files (held by a process) still count in df but NOT du."
```

**Human-Readable Breakdown:** Show filesystem free space, sum each user's home directory size, print a totals line, get a `du`-side total via `-c`, and explain why `du` and `df` may disagree.

**Reading it left to right:** `du -sh` is "summarize, human." `sort -h` sorts human-readable sizes. `awk` accumulates a rough total. `du -shc` adds a `total` row. The disagreement explanation matters when you cannot reconcile numbers during an incident.

**The story:** When a user complains "I can't write to `/home`," check `df` first (capacity), then `du` (which user is consuming). When `df` says full but `du` says empty, an unlinked-but-open log file is the usual culprit — `lsof +L1` finds it.

**Expected output:**

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/mapper/rhel-home  20G  6.5G   14G  33% /home
---
820M    /home/bob
1.2G    /home/carol
4.3G    /home/alice
---
820M    /home/bob
1.2G    /home/carol
4.3G    /home/alice
TOTAL (rough): 6
---
6.3G    total
---
Why du and df can disagree:
  - df sees blocks USED; du sees blocks REFERENCED by files.
  - Deleted-but-open files (held by a process) still count in df but NOT du.
```

**Switches**

| Token | Meaning |
|---|---|
| `du -sh` | Sum + human |
| `du -shc` | Sum + human + cumulative total |
| `df -h` | Filesystem free, human |
| `sort -h` | Sort human-readable sizes |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `du` denied on a home | `sudo du` — homes are mode 700 |
| `df` full but `du` empty | `lsof +L1` to find unlinked open files |
| `du` very slow on huge home | Use `--max-depth=1` to stop deep recursion |

---

### Task 6 — Capstone: audit home sizes and find orphaned homes

**Task statement:** *"Audit `/home`. Produce a report with (1) per-user disk usage sorted largest to smallest, (2) total `/home` consumption, (3) any home directories that do **not** have a corresponding entry in `/etc/passwd`. Save the report to `/tmp/home-audit.txt` and confirm it is non-empty."*

**Purpose:** Execute a complete `/home` audit on a single screen — the recipe an SRE runs before approving a "we need more storage" ticket, and the recipe a security auditor runs to find leftover accounts.

```bash
mkdir -p /tmp/home-audit-work && cd /tmp/home-audit-work

{
  echo "=== /home AUDIT — $(hostname) — $(date -Iseconds) ==="
  echo
  echo "[1] Per-user disk usage (largest first)"
  sudo du -sh /home/*/ 2>/dev/null | sort -hr

  echo
  echo "[2] Total /home consumption"
  sudo du -shc /home 2>/dev/null | tail -n 1

  echo
  echo "[3] Filesystem free space"
  df -h /home | awk 'NR==1 || /\/home$/'

  echo
  echo "[4] Orphaned home directories (no matching /etc/passwd entry)"
  HOMES_ON_DISK=$(ls -1 /home 2>/dev/null | sort)
  HOMES_IN_PASSWD=$(getent passwd | awk -F: '$6 ~ /^\/home\//{ sub(/^\/home\//,"",$6); print $6 }' | sort)
  ORPHANS=$(comm -23 <(echo "$HOMES_ON_DISK") <(echo "$HOMES_IN_PASSWD"))
  if [ -n "$ORPHANS" ]; then
    echo "$ORPHANS" | while read -r dir; do
      [ -n "$dir" ] || continue
      SIZE=$(sudo du -sh "/home/$dir" 2>/dev/null | awk '{print $1}')
      echo "  $dir  ($SIZE)  — no passwd entry"
    done
  else
    echo "  (none — every /home subdirectory has a matching passwd entry)"
  fi
} | tee /tmp/home-audit.txt

wc -l /tmp/home-audit.txt
test -s /tmp/home-audit.txt && echo "AUDIT: file exists and is non-empty"
```

**Human-Readable Breakdown:** Build a four-section report — per-user sizes, total, filesystem free, orphans — and tee it into a file. The orphan detector uses `comm -23` to print lines only in the on-disk list, then prints each orphan with its size.

**Layer stack you built:**

```text
/tmp/home-audit.txt                  <- the audit artifact
  ├── [1] per-user du                 <- consumption ranking
  ├── [2] cumulative /home du         <- one number for the directory
  ├── [3] df -h /home                 <- filesystem capacity
  └── [4] comm /home vs passwd        <- orphan detection
```

**The story:** This is the **canonical multi-user-host audit.** Section `[4]` catches the most dangerous case — a user was deleted from `passwd` (or LDAP / SSSD) but their home directory was left behind, possibly still containing SSH keys, GPG keys, or sensitive data. Compliance frameworks call these **abandoned accounts** and require explicit cleanup.

**Expected verification output:**

```text
=== /home AUDIT — webhost01 — 2026-03-17T09:30:00-04:00 ===

[1] Per-user disk usage (largest first)
4.3G    /home/alice/
1.2G    /home/carol/
820M    /home/bob/
312M    /home/exintern/

[2] Total /home consumption
6.7G    /home
6.7G    total

[3] Filesystem free space
Filesystem      Size  Used Avail Use% Mounted on
/dev/mapper/rhel-home  20G  6.7G   14G  33% /home

[4] Orphaned home directories (no matching /etc/passwd entry)
  exintern  (312M)  — no passwd entry

19 /tmp/home-audit.txt
AUDIT: file exists and is non-empty
```

**Cleanup**

```bash
rm -rf /tmp/home-audit-work
rm -f /tmp/home-audit.txt
```

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `du: Permission denied` | Run the audit as root (`sudo -i`) |
| Section `[4]` empty when you expect orphans | `getent passwd` is also reading LDAP — switch to `awk -F: '{print $6}' /etc/passwd` for local-only |
| `comm` says "file 1 is not in sorted order" | Inputs must be sorted — both pipelines end in `\| sort` |
| Orphan size hangs forever | Huge home — kill `du` and use `du --max-depth=1` |

---

## 🔍 `/home` Decision Guide

```
Need to act on /home on RHEL 9?
  │
  ├── "Create a new user with a home directory"
  │       └── ✅ `sudo useradd -m -s /bin/bash USER` (uses /etc/skel/)
  │
  ├── "Move a user's home to a new path"
  │       └── ✅ `sudo usermod -d /new/path -m USER`
  │
  ├── "Tighten home permissions cluster-wide"
  │       └── ✅ Edit /etc/login.defs HOME_MODE 0700 and UMASK 077
  │
  ├── "Find disk hog"
  │       └── ✅ `du -sh /home/* \| sort -hr \| head`
  │
  ├── "Delete a user and their home"
  │       └── ✅ `sudo userdel -r USER`  (NOTE: backup first)
  │
  └── "Audit for orphaned homes"
          └── ✅ Capstone Task 6 of this lab
```

---

## ✅ Lab Checklist (6 Tasks)

- [ ] 01 Inspect `/home` and confirm one subdirectory per regular user
- [ ] 02 Cross-check `/home/*` against `/etc/passwd`
- [ ] 03 Verify the `0700`/`0750` permission model
- [ ] 04 Inventory dotfiles and `/etc/skel/` skeleton
- [ ] 05 Measure disk usage with `du` and capacity with `df`
- [ ] 06 Capstone — audit per-user sizes, totals, and orphan homes

---

## ⚠️ Common Pitfalls

| Mistake | Symptom | Fix |
|---|---|---|
| `chmod 755 /home/USER` | Other users can list user's files | Restore to `0700` |
| `useradd USER` without `-m` | No `/home/USER` created | `sudo mkdir /home/USER && cp -a /etc/skel/. /home/USER/ && chown -R USER:USER /home/USER` |
| `userdel USER` without `-r` | Orphaned home left behind | Add `-r` or audit later |
| Hand-`rm` user home | RPM-owned files in `.config/` ignored | Use `userdel -r` |
| Confusing `~root` with `/home/root` | Root home is `/root`, not `/home/root` | FHS explicitly separates them |
| Hard-coding `/home/$USER` in scripts | Breaks for LDAP users with different homes | Use `$HOME` or `getent passwd` |
| Ignoring `.cache/` | Disk fills silently | `du -sh ~/.cache/` periodically |
| Editing `.bashrc` for root in `/home` | Wrong file | Edit `/root/.bashrc` for root |

---

## 🎯 Career & Interview Strategy

**RHCSA candidate**
- Know `useradd -m -s /bin/bash -G GROUP -u UID USER` cold. The `-m` is what creates `/home/USER`. The exam grades that the home exists with the right shell.

**RHCE candidate**
- Ansible `user` module: `create_home: yes`, `home: /home/{{ item.name }}`, `move_home: yes`. Map every flag to its `useradd` counterpart.

**SRE / Platform interview**
- "Disk full on /home — walk me through it." Answer: `df -h`, then `du -sh /home/* \| sort -hr`, then drill into top consumer, then `lsof +L1` if `du` and `df` disagree.

**DevOps**
- Service accounts never get a real `/home`. They get `nologin` shell and `/var/lib/SERVICE` for state. This is a design choice, not a bug.

**AI / MLOps**
- A multi-GPU host with 8 data scientists can fill `/home` in a week. Plan on `du -sh /home/*/conda /home/*/.cache/pip` audits weekly.

---

## 🔗 Related Labs

| Lab | Connection |
|---|---|
| [etc-directory](https://github.com/kelvintechnical/etc-directory) | `/etc/passwd` declares each user's home path |
| [root-directory](https://github.com/kelvintechnical/root-directory) | Root's home is `/root`, **not** `/home/root` |
| [var-directory](https://github.com/kelvintechnical/var-directory) | Service accounts use `/var/lib/SERVICE` instead of `/home` |
| [tmp-directory](https://github.com/kelvintechnical/tmp-directory) | Shared writable space outside `/home` |
| [media-directory](https://github.com/kelvintechnical/media-directory) | Per-user removable-media mount points |
| [srv-directory](https://github.com/kelvintechnical/srv-directory) | Site-shared data alternative to private homes |

---

## 👤 Author

**Kelvin R. Tobias**
[kelvinintech.com](https://kelvinintech.com) · [GitHub](https://github.com/kelvintechnical) · [LinkedIn](https://www.linkedin.com/in/kelvin-r-tobias-211949219)
