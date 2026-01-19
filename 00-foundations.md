# Module 0: Linux Architecture & Access (Chapters 1-2)

## 1. The Core Architecture
To an engineer, Linux is not just "an OS"; it is a modular system.
* **The Kernel:** The "Boss." Manages hardware. Users never talk to it directly.
* **The Shell:** The "Translator." Takes human commands (ls) and sends system calls.
* **Userspace:** Where apps live.

## 2. The Prompt Anatomy
`[student@servera ~]$`
* **student**: Current User.
* **servera**: Hostname.
* **~**: Current Directory (Home).
* ***: Regular User (Limited).
* **#**: Root User (Infinite power).

## 3. Critical Navigation
* `pwd`: Print Working Directory (Where am I?).
* `cd`: Change Directory.
    * `cd /etc`: Absolute path.
    * `cd ..`: Move up one level.
* `ls -a`: List all (shows hidden dotfiles).
