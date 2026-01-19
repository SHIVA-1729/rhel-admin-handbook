# Module 1: Linux File Systems & Inode Management

## 1. Absolute vs. Relative Paths
**The Engineering Rule:** Always use Absolute Paths in build scripts (CI/CD).
* **Absolute:** Starts with `/` (e.g., `/var/log`). Anchor to root.
* **Relative:** Depends on `pwd`. Dangerous in automation.

## 2. Inode Architecture: Hard vs. Soft Links
* **Soft Link (`ln -s`):** A shortcut. Points to the path. Breaks if file is moved.
* **Hard Link (`ln`):** A backup key. Points to the Inode. Data survives deletion.

## 3. Shell Expansions (Wildcards)
* `*`: Matches everything (Greedy).
* `?`: Matches one character.
* `[0-9]`: Matches a specific range (Safe filter).
