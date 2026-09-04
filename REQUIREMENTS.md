# Requirements: pvc-timestamp-hook

What a fresh machine needs before this skill runs. Tick each box once it is on the machine. Commands work in PowerShell on Windows and in any shell on macOS or Linux.

## Required

- [ ] **`date` command** (runs in the installed hook; Windows gets it from Git Bash, macOS and Linux have it built in)
  Check `bash -c "date +%A"`, install on Windows https://git-scm.com/downloads

## Optional

- [ ] **Python 3** (runtime, the fallback hook command when `date` is missing, and `python -m json.tool` for the settings file check)
  Check `python --version`, install https://python.org/downloads. Without `date` and without Python, the hook has no command to run
