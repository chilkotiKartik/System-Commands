<div align="center">

<img src="./assets/hero.svg" width="100%" alt="BSSE2001: System Commands"/>

<a href="https://github.com/chilkotikartik/System-Commands"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&duration=2600&pause=800&color=00FF9C&center=true&vCenter=true&width=780&height=42&lines=BSSE2001%3A%20System%20Commands%20%E2%80%94%20Open%20Source%20%C2%B7%20Full-Stack%20%C2%B7%20GitHub%3BInteractive%20Linux%20%26%20Bash%20learning%20vault%20and%20solved%20practical%20bank%3BClean%20Architecture%20%C2%B7%20Automated%20Setup%20%C2%B7%20Production%20Ready" alt="BSSE2001: System Commands animated summary"/></a>

<img src="https://img.shields.io/badge/Open%20Source-0A0E14?style=flat-square&labelColor=0A0E14&color=00FF9C" alt="Open Source"/> <img src="https://img.shields.io/badge/Full-Stack-0A0E14?style=flat-square&labelColor=0A0E14&color=00FF9C" alt="Full-Stack"/> <img src="https://img.shields.io/badge/GitHub-0A0E14?style=flat-square&labelColor=0A0E14&color=00FF9C" alt="GitHub"/>

</div>

<img src="./assets/divider.svg" width="100%" alt=""/>

> [!IMPORTANT]
> ### Educational Purpose & Disclaimer
> **This repository is an independent, open-source student study guide created strictly for personal education, peer learning, and self-study purposes.**
> It is **NOT** an official publication, nor affiliated with or endorsed by any educational institution. All code samples, problem walk-throughs, diagrams, and notes are curated to help students build intuition and command-line fluency.

<img src="./assets/divider.svg" width="100%" alt=""/>

## Innovative Learning Philosophy

Traditional Linux documentation is often dry and disconnected from practical problem-solving. This repository is built around three core pillars:

```
   ┌─────────────────────────────────────────────────────────────┐
   │                  THE SYSTEM-COMMANDS ENGINE                 │
   └──────────────────────────────┬──────────────────────────────┘
                                  │
         ┌────────────────────────┼────────────────────────┐
         ▼                        ▼                        ▼
  🧠 Visual Mental Models   🎯 Exact Solved Qs       🧪 Terminal Sandbox
  (Inodes, Paths, Math)    (Real Problem Patterns)  (Hands-on experiments)
```

1. **Intuitive Mental Models:** Master octal math, inode hierarchies, and stream redirection through crystal-clear diagrams instead of rote memorization.
2. **Real Problem-Solving Vault:** Solved question banks featuring command breakdowns, exact one-liners, and common trap explanations.
3. **Modular & Interactive:** Each week is structured as a self-contained learning module with direct indexes, cheat sheets, and terminal experiments.

<img src="./assets/divider.svg" width="100%" alt=""/>

## Repository Blueprint

```
📁 System-Commands/
│
├── 📂 Week-01/                                          # Week 1: Linux & Bash Foundations
│   ├── 📄 README.md                                    # Week 1 Hub & Quick Index
│   ├── 📝 Week1_Interactive_Notes.md                   # In-depth concepts & commands
│   └── 🎯 Week1_Bash_Practical_Questions_Solutions.md  # Solved Qs & Tricks
│
├── 📂 Week-02/                                          # [Upcoming] Text Processing, RegEx, sed, awk
├── 📂 Week-03/                                          # [Upcoming] Shell Scripting & Control Structures
├── 📂 Week-04/                                          # [Upcoming] Process Control & Signals
├── 📂 Week-05/                                          # [Upcoming] Inodes, File Systems & Archives
├── 📄 LICENSE                                          # MIT Open-Source License
└── 📄 README.md                                        # Master repository index
```

<img src="./assets/divider.svg" width="100%" alt=""/>

## Curriculum & Weekly Roadmap

| Week | Focus Topic | Notes | Practice & Solutions | Status |
| :---: | :--- | :---: | :---: | :---: |
| **01** | **Linux Architecture, Navigation, Wildcards & Permissions** | [ Notes](./Week-01/Week1_Interactive_Notes.md) | [ Solved Qs](./Week-01/Week1_Bash_Practical_Questions_Solutions.md) | ` Completed` |
| **02** | Text Filters, Regex (`grep`, `sed`, `awk`, `cut`, `sort`) | — | — | ` Upcoming` |
| **03** | Shell Scripting, Variables, Loops & Conditionals | — | — | ` Upcoming` |
| **04** | Process Management, Signals & Job Control (`kill`, `ps`, `cron`) | — | — | ` Upcoming` |
| **05** | Inodes, Links (`ln`), Storage & Archival (`tar`, `gzip`) | — | — | ` Upcoming` |
| **06** | Network Protocols & Data Ingestion (`curl`, `wget`, `ssh`) | — | — | ` Upcoming` |

<img src="./assets/divider.svg" width="100%" alt=""/>

## Week 01 Deep-Dive

<details open>
<summary><b> Click to expand Week 01 Highlights & Solved Problems</b></summary>
<br/>

### Core Concepts Mastered:
- **Path Resolution:** Absolute (`/level1/level2`) vs Relative (`../level2`, `./script.sh`).
- **File & Directory Mechanics:** `mv`, `cp`, `touch`, `mkdir -p`, `rm -rf`.
- **Pattern Matching (Globbing):** `*` (zero or more chars), `?` (single char), `[a-z]` (ranges).
- **MIME & Header Inspection:** `file *` (determines binary vs ASCII types independent of extension).
- **Security & Octal Math:** User, Group, Others permissions computation.

### Fast Problem Solver Index:

| Problem Target | One-Liner Command | Core Concept |
| :--- | :--- | :--- |
| Move all `.txt` files to `level1/` | `mv *.txt level1/` | Globbing & batch transfer |
| Inspect file types across folder | `file *` | Header magic byte check |
| Jump straight to nested directory | `cd /level1/level2` | Absolute path navigation |
| Set permissions: `rwx` (U), `--x` (G), `-w-` (O) | `chmod 712 systemcommands.txt` | $4+2+1=7$, $1=1$, $2=2$ |
| Create file with octal name for `r-x`, `r--`, `-w-` | `touch 542.digits` | Octal representation math |
| Create multiple directories in one call | `mkdir dir1 dir2` | Multi-target creation |
| Relocate file & purge source directory | `mv dir_1/file_1 dir_2/ && rm -rf dir_1` | Safe chaining & removal |

👉 **[Jump to Full Week 1 Solved Sheet with Step-by-Step Explanations](./Week-01/Week1_Bash_Practical_Questions_Solutions.md)**

</details>

<img src="./assets/divider.svg" width="100%" alt=""/>

## Core Command Matrix

```bash
# 🧭 1. Navigation & Path Resolution
pwd                      # Print absolute path of current working directory
cd /target/dir           # Jump to absolute path
cd ..                    # Move up one level
cd ~                     # Return to user home ($HOME)

# 📁 2. File & Directory Lifecycle
touch file.txt           # Create empty file or update timestamp
mkdir -p a/b/c           # Create recursive directory tree safely
mv src.txt dest/         # Move or rename file/folder
cp -r folder/ backup/    # Recursively copy directory
rm -rf junk/             # Forceful recursive deletion (exercise care!)

# 🔍 3. Inspection & Telemetry
ls -lah                  # List all items with permissions, owners, and sizes
file *                   # Query actual file format (ignores false extensions)
cat file.txt             # Concatenate and print entire file content

# 🔒 4. Permissions & Octal Calculation
# Read(4) | Write(2) | Execute(1)
chmod 755 app.sh         # Owner: rwx (7) | Group: r-x (5) | Others: r-x (5)
chmod 644 config.json    # Owner: rw- (6) | Group: r-- (4) | Others: r-- (4)
chmod 700 id_rsa         # Owner: rwx (7) | Group: --- (0) | Others: --- (0)
```

<img src="./assets/divider.svg" width="100%" alt=""/>

## Interactive Terminal Sandbox Preview

```
┌──(scholar㉿linux-box)-[~/System-Commands]
└─$ git status
On branch main
Your branch is up to date with 'origin/main'.

┌──(scholar㉿linux-box)-[~/System-Commands]
└─$ tree -L 2
.
├── LICENSE
├── README.md
└── Week-01
    ├── README.md
    ├── Week1_Bash_Practical_Questions_Solutions.md
    └── Week1_Interactive_Notes.md

1 directory, 5 files
```

<img src="./assets/divider.svg" width="100%" alt=""/>

## Contributing & Community

We believe in open, peer-to-peer knowledge sharing! Have a cleaner one-liner or alternative practice problem?

1. **Fork** the repository
2. **Create** your branch: `git checkout -b feature/Week02Solutions`
3. **Commit** your enhancements: `git commit -m 'Add Week 2 text processing notes'`
4. **Push** to branch: `git push origin feature/Week02Solutions`
5. **Open** a Pull Request!

<img src="./assets/divider.svg" width="100%" alt=""/>

## License & Copyright

Distributed under the **MIT License**. See [`LICENSE`](./LICENSE) for full legal text and permissions.

```text
Copyright (c) 2026 Kartik Chilkoti and Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this study repository and associated documentation files to use, study,
copy, modify, merge, and distribute for educational and non-commercial purposes.
```

<img src="./assets/divider.svg" width="100%" alt=""/>

<div align="center">

### Made with for Open Learning
*Dedicated to mastering Linux, Bash, and Systems Engineering.*

⭐ **Star this repo to support open peer learning!**

</div>

<div align="center">

<img src="./assets/divider.svg" width="100%" alt=""/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0A0E14,50:00B4FF,100:00FF9C&height=115&section=footer&text=BSSE2001%3A%20SYSTEM%20COMMANDS%20%C2%B7%20KARTIK%20CHILKOTI&fontSize=16&fontColor=E2E8F0&fontAlignY=70&animation=fadeIn" width="100%" alt="Footer"/>

</div>
