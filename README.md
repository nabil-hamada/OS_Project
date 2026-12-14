# Operating Systems Project

**Linux System Administration, Automation, and Development Environment**

A two-part project on Ubuntu Linux: Bash automation scripts (Subproject 1) and a programming environment with Git and GitHub version control (Subproject 2).

**Team:** Nabil Hamada, Samy Gamal

## Repository structure

```
OS_Project/
├── Subproject_1/        Six Bash scripts
├── Subproject_2/        Example programs in five languages
├── reports/             Report files written by the scripts
├── Source/              Test directories used by the scripts
├── Destination/
├── Documents/
├── Search_Test/
├── Permissions_Test/
├── Test_Management/
├── Backups/             Backup archives (.tar.gz)
├── Restored_Test_Management/
└── .gitignore
```

## Subproject 1: Linux command-line management and automation

| Script | Task | What it does |
|---|---|---|
| `Manage_filed.sh` | 4.1 Directory and file management | Creates the project directories and sample files, then a menu to copy, move, rename, delete the test file, show the structure, and demonstrate absolute and relative paths |
| `Searching_and_text_processing2.sh` | 4.2 Searching and text processing | `find`, `grep`, `head`, `tail`, `sort`, `uniq`, `wc` and pipes; saves results to `reports/search_report.txt` |
| `Permissions_management3.sh` | 4.3 Permissions and users/groups | `chmod` on test files, user and group information; saves `reports/permissions_report.txt` |
| `System_information4.sh` | 4.4 System information report | `whoami`, `date`, `hostname`, `pwd`, `df`, `free`, `ps`; saves `reports/system_report.txt` |
| `Automated_backup5.sh` | 4.5 Automated backup | Date-stamped `tar` backups, restore of a selected file, handling of a missing source directory |
| `Advanced_Bash_script6.sh` | 4.6 Advanced Bash script | Menu-driven script with functions, input validation, exit-status checks and logging |

### Running the scripts

The scripts work inside `$HOME/OS_Project`, so clone the repository into your home directory:

```bash
git clone https://github.com/nabil-hamada/OS_Project.git ~/OS_Project
cd ~/OS_Project/Subproject_1
chmod +x *.sh
./Manage_filed.sh
```

Run each script the same way. The scripts use only safe test directories under `$HOME/OS_Project`. They do not change or remove files that belong to the system or other users, and the user and group administration commands in `Permissions_management3.sh` are only displayed, not executed.

## Subproject 2: Programming environment and version control

Every program multiplies 5 by 3 and prints `Result = 15`.

| Language | Type | Source | Commands (from `Subproject_2/`) |
|---|---|---|---|
| Python | Interpreted | `python.py` | `python3 python.py` |
| C | Compiled | `main.c` | `gcc main.c -o main` then `./main` |
| C++ | Compiled | `main.cpp` | `g++ main.cpp -o main` then `./main` |
| Java | Compiled to bytecode | `main.java` | `javac main.java` then `java main` |
| Bash | Interpreted | `script.sh` | `bash script.sh` |

Generated files (the `build/` directory, compiled executables and `.class` files) are not kept in the repository.

### Git and GitHub workflow

The history in this repository shows:

- configuring Git, `git status`, `git add`, `git commit`, `git log`
- reviewing changes with `git diff`
- `git push` and `git pull` with a GitHub remote; authentication with GitHub CLI (`gh auth login`), so no password or token is stored in the project
- branching (`git switch -c`), committing on a branch and merging it into `main`
- a merge conflict between two branches, resolved and committed

## Requirements

Ubuntu Linux, Bash, Python 3, GCC/G++, a Java JDK (`javac`, `java`), Git, and optionally GitHub CLI (`gh`).

```bash
sudo apt update
sudo apt install git build-essential default-jdk python3
```

## Documentation

The final report explains every command, script and demonstration, with screenshots. It also contains the AI-use declaration: AI tools were used as a learning and review assistant, and all use is disclosed in the report.
