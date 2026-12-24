# Day 4: Mastering the Linux Prompt & Introduction to Basic Commands

**Module:** Linux Essentials for DevOps Professionals  
**Date:** 2026-12-24  
**Topics Covered:**
- Command Prompt customization using `PS1` (Topic 04)
- The 8 families of Linux basic commands (Topic 05)
- Hands-on terminal practice with System Information & Help commands (`df`, `free`, `lscpu`, `man`)

---

## 1. Customising the Command Prompt (`PS1`)

The Linux prompt is controlled by a shell variable named `PS1`. Modifying `PS1` changes what the terminal displays — colours, time, host, and current path.

### Common `PS1` Escape Codes

| Code | Shows | Example |
|------|-------|---------|
| `\u` | Username | `student` |
| `\h` | Hostname (short) | `cloudblitz` |
| `\w` | Full current path | `~/projects/app` |
| `\W` | Current folder only | `app` |
| `\$` | `$` for normal user, `#` for root | `$` |
| `\t` | Time (24-hr `HH:MM:SS`) | `14:05:33` |
| `\d` | Date | `Tue Nov 03` |
| `\n` | New line | `↵` |

### Try It — Live (Current Session Only)

```bash
# 1. View the current prompt definition
echo $PS1
# Output: \u@\h:\w\$

# 2. Customize the prompt for this session
PS1='[\t] \u@\h:\W\$ '
# Result: [14:05:33] student@cloudblitz:~$
```

### Make Prompt Changes Permanent (Bash)

1. Back up your config file first:
   ```bash
   cp ~/.bashrc ~/.bashrc.bak
   ```
2. Add your `PS1` line at the end of `~/.bashrc`:
   ```bash
   PS1='[\t] \u@\h:\W\$ '
   ```
3. Reload without logging out:
   ```bash
   source ~/.bashrc
   ```

> **Pro tip:** Colour the hostname differently on production servers so you never confuse *prod* with *dev*. ANSI colour codes look like `\[\e[1;32m\] ... \[\e[0m\]`. Zsh users can explore **Oh My Zsh** or **Starship**.

![PS1 Prompt Customization](./screenshots/01-ps1-prompt-customization.jpg)

---

## 2. Introduction to Linux Basic Commands (8 Families)

Instead of memorizing hundreds of commands, group them into **8 families**. Today's focus is **System Information**.

| # | Family | Purpose | Example Commands |
|---|--------|---------|------------------|
| 1 | **System Information** *(Day 4 focus)* | Know the machine before you touch it | `free`, `lscpu`, `df`, `whoami`, `tty` |
| 2 | **Navigation** | Move around the file system | `pwd`, `cd`, `ls` |
| 3 | **Files & Directories** | Create, copy, move, delete | `touch`, `mkdir`, `cp`, `mv`, `rm` |
| 4 | **Viewing Content** | Read files & logs | `cat`, `less`, `head`, `tail` |
| 5 | **Users & Permissions** | Manage who can do what | `sudo`, `useradd`, `chmod`, `chown` |
| 6 | **Processes** | Inspect and stop running processes | `ps`, `top`, `kill` |
| 7 | **Networking** | Connect, test & transfer | `ip`, `ping`, `ssh`, `curl` |
| 8 | **Help & Docs** | Look things up instead of memorizing | `man`, `--help`, `whatis` |

![Linux Basic Commands - 8 Families](./screenshots/02-linux-basic-commands-families.jpg)

---

## 3. Hands-On Terminal Practice

### Disk Usage (`df`)

```bash
# Default output (1K-blocks)
df

# Human-readable sizes (-h) + filesystem type (-T)
df -hT
```

Observed output highlights (`df -hT`):
- `/` (`overlay`): `20G` total, `126M` used, `20G` avail (`1%`)
- `/dev` (`tmpfs`): `64M` total, `0` used (`0%`)
- `/dev/shm` (`shm`): `64M` total, `0` used (`0%`)
- `/etc/hosts` (`/dev/nvme1n1`, `xfs`): `100G` total, `21G` used, `80G` avail (`21%`)
- `/proc/acpi` (`tmpfs`): `4.0K` total (`0%`)

> Note: Typing `fd` returned `zsh: command not found: fd` — watch out for the typo; the disk-free command is `df`.

![Terminal df command](./screenshots/03-terminal-df-command.jpg)

### Memory Usage (`free`)

```bash
# Default output (KiB)
free

# Human-readable output
free -h
```

Observed output (`free -h`):
- **Mem:** `14Gi` total, `5.2Gi` used, `4.2Gi` free, `122Mi` shared, `5.6Gi` buff/cache, `9.3Gi` available
- **Swap:** `0B`

![Terminal free -h prompt](./screenshots/04-terminal-free-prompt.png)
![Terminal free output](./screenshots/05-terminal-free-output.png)

### CPU Info & Manual Pages (`lscpu`, `man`)

```bash
# Reading command manuals
man lscpu
man df
```

> Note: `lscpu free` produced `lscpu: bad usage` because `lscpu` and `free` are two separate commands, not arguments to each other. Run them separately (`lscpu` and `free -h`), or check usage with `lscpu --help` / `man lscpu`.

![Terminal lscpu and man](./screenshots/06-terminal-lscpu-and-man.png)
