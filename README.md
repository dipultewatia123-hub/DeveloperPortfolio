# CSE103 Lab Portfolio — Computer Fundamentals & Career Pathways

![Institution](https://img.shields.io/badge/University-K.R.%20Mangalam%20University-blue)
![Programme](https://img.shields.io/badge/Programme-BCA%20(AI%20%26%20Data%20Science)-informational)
![Semester](https://img.shields.io/badge/Semester-1%20(Batch%202026--2029)-brightgreen)
![Status](https://img.shields.io/badge/Status-Completed-success)

---

## Student Details
* **Name:** Dipul Tewatia
* **Roll No:** 2601060151
* **Programme:** BCA (Artificial Intelligence & Data Science), Semester 1
* **Course:** CSE103 — Computer Fundamentals & Career Pathways
* **University:** K.R. Mangalam University, Gurugram
* **Email:** `2601060151@krmu.edu.in`
* **GitHub:** [github.com/dipultewatia123-hub](https://github.com/dipultewatia123-hub)
* **LinkedIn:** [linkedin.com/in/dipul-tewatia-372826432](https://www.linkedin.com/in/dipul-tewatia-372826432)
* **Live Portfolio:** [dipultewatia123-hub.github.io/developer-portfolio](https://dipultewatia123-hub.github.io/developer-portfolio/)[cite: 1, 12, 18]

---

## Overview
This repository indexes and documents all practical lab records completed for **CSE103 (Labs 1 to 4)**, covering Python number-system conversion, Windows system diagnostics, Linux shell scripting and process management, Git/GitHub version control and REST API interaction, and developer portfolio deployment[cite: 1, 20, 39, 49, 53].

---

## Complete Lab Record File Index

### Lab 1 — Number Systems, Hardware Diagnostics & Process Inspection
| File | Topic / Experiment | Key Contents & Outcomes |
| :--- | :--- | :--- |
| `cs lab 1.4.pdf` | Decimal-to-Binary & Binary-to-Decimal Converter | Python CLI program (`D2B` and `B2D` modes) using standard input (`sys.stdin`) and built-in `bin()` / `int(..., 2)` conversions[cite: 53]. |
| `cs 1.5.pdf` | Windows 11 System Specifications & Resource Monitoring | Hardware/OS audit (Intel Core i5-13420H, 16 GB DDR5 RAM, 477 GB NVMe SSD, Windows 11 25H2) and Task Manager performance graphs (CPU, Memory, Disk, GPU, Wi-Fi)[cite: 49, 50, 51, 52]. |
| `cs1.7.pdf` | Windows Task Manager Process & PID Inspection | Active background/foreground process resource breakdown and Process ID (PID) mapping for Microsoft Edge, WhatsApp, and Windows Explorer[cite: 48]. |

---

### Lab 2 — Linux Command Line, Text Processing & Bash Scripting
| File | Topic / Experiment | Key Contents & Outcomes |
| :--- | :--- | :--- |
| `cs2.1.pdf` | Basic Shell Scripts & System Information Report | `script1` (variables and formatted lab banner) and `script5` (automated system report capturing date, CPU model, `free` memory, `df` disk usage, top 5 CPU processes, and `uptime`)[cite: 45, 46]. |
| `cs2.2.pdf` | Loops, Conditionals, Functions & Timestamped Backups | `script2` (`for`/`while` loops, powers of 2, even/odd check), `script3` (`is_prime()` function with CLI arguments), and `script4_backup.sh` (`tar -czf` automated backup with rotation keeping the 3 most recent archives)[cite: 44, 46, 47]. |
| `cs2.3.pdf` | Linux File System Navigation & File Manipulation | Directory hierarchy creation (`mkdir -p`), relative/absolute navigation (`cd`, `pwd`), copying, moving, renaming (`cp`, `mv`), hidden files, and cleanup (`rm`, `rmdir`)[cite: 43]. |
| `cs2.4.pdf` | CSV Text Processing & Data Extraction (`students.csv`) | Filtering, sorting, and calculating statistics using `wc -l`, `grep`, `sort`, and `awk` (computing total marks `624`, average `69.33`, and extracting high scorers)[cite: 42]. |
| `cs2.5.pdf` | Linux Process Management, Permissions & Memory/Disk Monitoring | Inspecting processes (`ps aux`, `ps -u`, `top`), background jobs & signals (`sleep 120 &`, `kill`), file permissions (`chmod 744` / `644`, `chown`), and system metrics (`free -h`, `df -h`)[cite: 40, 41]. |
| `cs2.6.pdf` | Bash Script Debugging & Input Validation | Tracing syntax errors with `bash -x` (`buggy_script.sh` -> `fixed_script.sh`) and enforcing command-line argument validation with exit status checks (`safe_script.sh`)[cite: 39]. |

---

### Lab 3 — Git Version Control, Branching & REST API Interaction
| File | Topic / Experiment | Key Contents & Outcomes |
| :--- | :--- | :--- |
| `cs 3.1.pdf` | Git Setup, Repository Initialization & `.gitignore` | Global Git configuration (`user.name`, `user.email`, `init.defaultBranch=main`), `git init`, inspecting `.git/` internals, and ignoring Python artifacts (`__pycache__/`, `*.pyc`, `.env`)[cite: 37]. |
| `cs3.2.pdf` | Staging, Diffs, Commits & Remote GitHub Push | Tracking changes with `git status`, `git diff`, and `git diff --staged`; Conventional Commits (`feat:`, `fix:`, `docs:`); and linking `origin` (`git remote add`, `git push -u origin main`)[cite: 35]. |
| `cs3.3.pdf` | Remote Syncing (`git pull`) & Changelog Documentation | Creating `CHANGELOG.md`, pulling remote edits made directly on GitHub (`git pull`), and inspecting commit history via `git log --oneline`[cite: 34]. |
| `cs3.4.pdf` | Structured Markdown Documentation (`README.md`) | Authoring `README.md` and `MARKDOWN_GUIDE.md` using `nano` and heredocs (`cat << 'EOF'`), incorporating Shields.io badges, directory trees, tables, and code blocks[cite: 32]. |
| `cs3.5.pdf` | Branching, Merge Conflict Resolution & Stashing | Creating `feature-branch`, resolving a merge conflict in `main.py`, visualizing branch topology (`git log --all --oneline --graph`), and using `git stash` / `git stash pop`[cite: 27, 29]. |
| `cs3.6.pdf` | REST API Testing & JSON Parsing with `curl` and `jq` | Querying JSONPlaceholder and GitHub REST APIs (`GET`, HTTP `401`/`404` status checks with `curl -I`), filtering JSON fields with `jq`, and committing `users.json`[cite: 20, 21, 28]. |

---

### Lab 4 — Developer Branding, Resume, Coding Platforms & Portfolio
| File | Question | Topic / Experiment | Key Contents & Outcomes |
| :--- | :--- | :--- | :--- |
| `cs4.1.pdf` | Q 4.2 | ATS-Friendly Technical Resume | Single-column, one-page technical resume (`my_resume_v1.pdf`) structured into 6 standard sections with action-verb bullets and uploaded to `developer-portfolio`[cite: 17, 18]. |
| `cs4.2.pdf` | Q 4.1 | GitHub Developer Profile & LinkedIn Setup | Configured `@dipultewatia123-hub`, created the special profile README repo (`dipultewatia123-hub/dipultewatia123-hub`), pinned key repositories, and updated LinkedIn profile details[cite: 12, 13, 14, 15, 16]. |
| `cs4.3.pdf` | Q 4.3 | Project Repository Organization | Standardized `cse103-lab-LAB3` into `src/`, `tests/`, and `docs/` with full `.gitignore` rules, and built the central `developer-portfolio` index repository[cite: 8, 9, 10]. |
| `cs4.4.pdf` | Q 4.4 | Coding Platforms & Progress Tracker | Set up profiles on HackerRank (earned **Python (Basic)** certificate), LeetCode, and freeCodeCamp (88 Responsive Web Design steps), tracked via `PROGRESS.md`[cite: 6, 7]. |
| `cs4.5.pdf` | Q 4.5 | Six-Semester Learning Roadmap | Self-assessed starting skills and committed `LEARNING_ROADMAP.md` mapping Semesters 1–6 toward Full-Stack Development and AI/LLM Engineering[cite: 4, 5]. |
| `cs4.6.pdf` | Q 4.6 | Portfolio Website & Viva Presentation | Built and deployed responsive portfolio (`index.html`) on GitHub Pages, cross-linked on GitHub/LinkedIn, and prepared an 8–10 minute viva walkthrough[cite: 1, 2, 3]. |

---

## Technical Skills Demonstrated
* **Programming & Scripting:** Python (CLI I/O, number conversions, data structures), Bash / Shell Scripting (loops, functions, backups, debugging)[cite: 4, 44, 46, 53]
* **Operating Systems & CLI:** Linux (Ubuntu on WSL), File Systems & Permissions (`chmod`, `chown`), Process Management (`ps`, `top`, `kill`), Text Processing (`grep`, `awk`, `sort`), Windows Task Manager[cite: 10, 40, 41, 42, 48]
* **Version Control & Web:** Git, GitHub, GitHub Pages, Markdown, HTML & CSS[cite: 1, 32]
* **APIs & Tools:** REST APIs (`curl`, `jq`, Postman), VS Code[cite: 11, 21]

---

## Linked Repositories & Profiles
* **Developer Portfolio Repo:** [github.com/dipultewatia123-hub/developer-portfolio](https://github.com/dipultewatia123-hub/developer-portfolio)[cite: 1]
* **CSE103 Lab 3 Repo:** [github.com/dipultewatia123-hub/cse103-lab-LAB3](https://github.com/dipultewatia123-hub/cse103-lab-LAB3)[cite: 8]
* **Six-Semester Roadmap Repo:** [github.com/dipultewatia123-hub/Learning-Road-Map](https://github.com/dipultewatia123-hub/Learning-Road-Map)[cite: 4]
* **HackerRank:** [hackerrank.com/profile/dipultewatia123](https://www.hackerrank.com/profile/dipultewatia123)[cite: 6]
* **LeetCode:** [leetcode.com/u/dipultewatia123](https://leetcode.com/u/dipultewatia123/)[cite: 6]
* **freeCodeCamp:** [freecodecamp.org/dipultewatia123](https://www.freecodecamp.org/dipultewatia123)[cite: 6]
