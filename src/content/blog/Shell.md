---
title: Bash vs Batch/CMD vs PowerShell
description: "A quick cheatsheet of Bash, PowerShell and Batch (CMD)"
pubDate: 2026-08-01
heroImage: ../../assets/blog/logo_bash.png
heroSize: small
tags:
    - name: Cheatsheet
      backgroundColor: gray
---

Three command-line languages, three philosophies:
- **Bash** (1989): the Unix/Linux standard, where everything is **text** piped between small tools like `grep`, `sed` and `awk`.
  *Signature features:* process substitution `<(cmd)`, here-documents `<<EOF`, brace expansion `{1..5}`.
- **Batch/CMD**: the legacy Windows shell, inherited from MS-DOS, simple but quirky.
  *Signature features:* runs on virtually any Windows PC with no setup, double-click `.bat` files, available in Windows recovery mode.
- **PowerShell** (2006): the cross-platform shell built on .NET, which pipes **objects** instead of text.
  *Signature features:* consistent `Verb-Noun` commands, built-in discovery (`Get-Help`, `Get-Member`), direct access to .NET libraries.

**Rule of thumb:** Bash for servers and development, PowerShell for Windows automation, Batch for old or very simple scripts.
<br>
<br>
<br>
 
## 0. Terminology
| Term              | Meaning                                                              | Example                                                                                |
| ----------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Directory         | Same thing as a "folder"                                             | `Documents`                                                                            |
| Current directory | The folder you're currently "in"                                     | `.`                                                                                    |
| Path              | The address of a file or folder                                      | `C:\Users\You\Documents\report.txt`                                                    |
| Root              | The very top of the directory tree                                   | `C:\` or `/`                                                                           |
| Filename          | The file's name, usually including its extension                     | `report.txt`                                                                           |
| Extension         | The suffix that hints at the file's type                             | `.txt`                                                                                 |
| Absolute path     | Full path from the root, works from anywhere                         | `C:\Users\You\Documents\report.txt`                                                    |
| Relative path     | Path from where you currently are, shorter if you're already nearby  | If your current directory is `C:\Users\You\`, you can just type `Documents\report.txt` |
| CLI               | Command-Line Interface, where you type commands                      | Bash prompt                                                                            |
| Shell             | A program that interprets commands and launches other programs       | `bash`, `cmd.exe`, `pwsh`                                                              |
| Terminal          | The window or app that handles text input/output and runs a shell    | Windows Terminal, GNOME Terminal                                                       |
| Console           | Historically a physical terminal; often used as a synonym today      |                                                                                        |
 
 
## 1. Navigation
 
|                                   | bash                                       | Batch/Cmd                   | PowerShell                                                       |
| --------------------------------- | ------------------------------------------ | --------------------------- | ---------------------------------------------------------------- |
| Current directory (shorthand)     | >                                          | >                           | `.`                                                              |
| Parent directory (shorthand)      | >                                          | >                           | `..`                                                             |
| Home directory (shorthand)        | `~`                                        | `%USERPROFILE%`             | `~`                                                              |
| Folder separator                  | `/`                                        | `\` (often accepts `/` too) | `\` or `/`                                                       |
| Folder/file name case sensitivity | Case-sensitive (`Documents` ≠ `documents`) | >                           | Case-insensitive on Windows (PowerShell on Linux is sensitive)   |
| Change directory                  | `cd`                                       | `cd` (`cd /d` to change drive) | `cd` (`Set-Location`)                                         |
| Print working directory           | `pwd`                                      | `cd` (no args)              | `pwd` (`Get-Location`)                                           |
| List files                        | `ls`                                       | `dir`                       | `Get-ChildItem` (`dir`, `ls` on Windows)                         |
| Clear screen                      | `clear`                                    | `cls`                       | `Clear-Host` (`cls`, `clear`)                                    |
| Get help                          | `man cmd` / `cmd --help`                   | `cmd /?`                    | `Get-Help cmd`                                                   |
| Exit shell                        | `exit`                                     | `exit`                      | `exit`                                                           |
 
 
---
 
## 2. File Operations
 
Short aliases such as `cp`, `mv`, `rm` and `cat` exist in PowerShell on Windows only. On Linux/macOS they run the native programs.
 
|                        | bash             | Batch/Cmd            | PowerShell                                     |
| ---------------------- | ---------------- | -------------------- | ---------------------------------------------- |
| Copy file              | `cp`             | `copy`               | `Copy-Item` (`cp`, `copy`)                     |
| Move/rename file       | `mv`             | `move` / `ren`       | `Move-Item` (`mv`, `move`)                     |
| Delete file            | `rm`             | `del` / `erase`      | `Remove-Item` (`rm`, `del`)                    |
| Make directory         | `mkdir`          | `mkdir` / `md`       | `New-Item -ItemType Directory` (`mkdir`, `md`) |
| Remove empty directory | `rmdir`          | `rmdir` / `rd`       | `Remove-Item` (`rmdir`, `rd`)                  |
| Remove with contents   | `rm -r`          | `rmdir /s`           | `Remove-Item -Recurse`                         |
| View file contents     | `cat`            | `type`               | `Get-Content` (`cat`, `type`)                  |
| Find files             | `find`           | `dir /s /b` / `where /r` | `Get-ChildItem -Recurse`                   |
| Find text in files     | `grep`           | `findstr`            | `Select-String` (`sls`)                        |
| Compare files          | `diff`           | `fc`                 | `Compare-Object (gc a) (gc b)`                 |
| Wildcard (any chars)   | >                | >                    | `*`                                            |
| Wildcard (single char) | >                | >                    | `?`                                            |
 
---
 
## 3. Redirection & Piping
 
|                                     | bash        | Batch/Cmd | PowerShell                               |
| ----------------------------------- | ----------- | --------- | ---------------------------------------- |
| Print text                          | >           | `echo`    | `echo` (`Write-Output`)                  |
| Redirect output (stdout, overwrite) | >           | >         | `>`                                      |
| Redirect output (stdout, append)    | >           | >         | `>>`                                     |
| Redirect errors (stderr)            | >           | >         | `2>`                                     |
| Merge errors into output            | >           | >         | `2>&1`                                   |
| Redirect input (stdin)              | >           | `<`       | `Get-Content file \| cmd` (no `<`)       |
| Pipe                                | >           | >         | `\|`                                     |
| What the pipe carries               | >           | Text      | .NET objects (text for native programs)  |
| Null device (discard output)        | `/dev/null` | `NUL`     | `$null`                                  |
 
---
 
## 4. Chaining
 
|                              | bash          | Batch/Cmd          | PowerShell                                 |
| ---------------------------- | ------------- | ------------------ | ------------------------------------------ |
| Chain regardless of result   | `;`           | `&`                | `;`                                        |
| Run next **only if success** | >             | `&&`               | `&&` (7.0+), or `if ($?) { cmd2 }`         |
| Run next **only if failure** | >             | `\|\|`             | `\|\|` (7.0+), or `if (-not $?) { cmd2 }`  |
| Success check basis          | exit code `0` | `%ERRORLEVEL%` `0` | `$?` (boolean), `$LASTEXITCODE` (native)   |
 
 
---
 
## 5. Variables & Environment
 
|                                | bash                      | Batch/Cmd                     | PowerShell                 |
| ------------------------------ | ------------------------- | ----------------------------- | -------------------------- |
| Set variable                   | `VAR=value` (no spaces)   | `set VAR=value`               | `$var = value`             |
| Read variable                  | `$VAR` / `${VAR}`         | `%VAR%`                       | `$var` / `$env:VAR`        |
| List all env vars              | `env` / `printenv`        | `set`                         | `Get-ChildItem Env:`       |
| Export to child processes      | `export VAR=value`        | `set VAR=value`               | `$env:VAR = "value"`       |
| Persist for future sessions    | add to `~/.bashrc`        | `setx VAR value`              | add to `$PROFILE`          |
| Local/scoped variable          | `local var=value` (in functions) | `setlocal`             | automatic inside functions |
| Delayed expansion (loop quirk) | *(not needed)*            | `setlocal enabledelayedexpansion` + `!var!` | *(not needed)* |
| Current username               | `$USER`                   | `%USERNAME%`                  | `$env:USERNAME` (Windows)  |
| Computer/hostname              | `$HOSTNAME`               | `%COMPUTERNAME%`              | `$env:COMPUTERNAME` (Windows) |
| Temp directory                 | `${TMPDIR:-/tmp}`         | `%TEMP%`                      | `$env:TEMP` (Windows)      |
 
### Running programs
 
|                   | bash                                   | Batch/Cmd                                  | PowerShell                               |
| ----------------- | -------------------------------------- | ------------------------------------------ | ---------------------------------------- |
| Command discovery | `$PATH` only                           | **Current folder first**, then `%PATH%`    | `$env:PATH` only                         |
| Run from here     | `./script.sh`                          | `script.bat`                               | `.\script.ps1`                           |
| Security          | Current folder not searched by default | A planted file can run unintentionally     | Current folder not searched by default   |
 
### Common locations (Linux / Windows)
 
|                        | bash (Linux)               | Batch/Cmd                                 | PowerShell (Windows)                          |
| ---------------------- | -------------------------- | ----------------------------------------- | --------------------------------------------- |
| System root            | `/`                        | `%SystemDrive%\`                          | `$env:SystemDrive\`                           |
| All users' folders     | `/home`                    | `C:\Users`                                | `C:\Users`                                    |
| Your user directory    | `~` (`/home/{user}`)       | `%USERPROFILE%`                           | `$HOME` / `~`                                 |
| System configuration   | `/etc`                     | Registry (`C:\Windows\System32\config`)   | Registry (`HKLM:\`)                           |
| Installed programs     | `/usr/bin`, `/usr/sbin`    | `%ProgramFiles%`, `%ProgramFiles(x86)%`   | `$env:ProgramFiles`, `${env:ProgramFiles(x86)}` |
| Shared program data    | `/var/lib`                 | `%ProgramData%`                           | `$env:ProgramData`                            |
| User configuration     | `~/.config/{app}/`         | `%APPDATA%\{App}\`                        | `$env:APPDATA\{App}\`                         |
| User cache             | `~/.cache/{app}/`          | `%LOCALAPPDATA%\{App}\Cache\`             | `$env:LOCALAPPDATA\{App}\Cache\`              |
| User data              | `~/.local/share/{app}/`    | `%LOCALAPPDATA%\{App}\`                   | `$env:LOCALAPPDATA\{App}\`                    |
 
---
 
## 6. String Formatting
 
|                               | bash                            | Batch/Cmd                                 | PowerShell         |
| ----------------------------- | ------------------------------- | ----------------------------------------- | ------------------ |
| Literal string                | `'text'`                        | *(none: `%var%` still expands in quotes)* | `'text'`           |
| Variable-expanding string     | `"text $var"`                   | `"text %var%"`                            | `"text $var"`      |
| Escape character              | `\`                             | `^` (`%%` for `%` in scripts)             | `` ` `` (backtick) |
| Line continuation             | `\`                             | `^`                                       | `` ` `` (backtick) |
| New line                      | `\n` (in `$'...'` or `echo -e`) | two `echo` calls                          | `` `n ``           |
| Tab                           | `\t` (in `$'...'` or `echo -e`) | literal tab character                     | `` `t ``           |
| Carriage return               | `\r` (in `$'...'` or `echo -e`) | *(no native)*                             | `` `r ``           |
| Literal escape character      | `\\`                            | `^^`                                      | ``` `` ```         |
| Comment                       | `#`                             | `REM` or `::`                             | `#`                |
 
---
 
## 7. System
 
|                          | bash                    | Batch/Cmd                       | PowerShell                               |
| ------------------------ | ----------------------- | ------------------------------- | ---------------------------------------- |
| List processes           | `ps`                    | `tasklist`                      | `Get-Process`                            |
| Kill process             | `kill`                  | `taskkill`                      | `Stop-Process`                           |
| Which/where is a command | `command -v` / `which`  | `where`                         | `Get-Command` (`gcm`)                    |
| Ping                     | `ping`                  | `ping`                          | `ping` / `Test-Connection`               |
| Network config           | `ip a` (`ifconfig`, old) | `ipconfig`                     | `Get-NetIPConfiguration` (Windows)       |
| Download a file          | `curl -O` / `wget`      | `curl -O` (Windows 10 1803+)    | `Invoke-WebRequest -OutFile`             |
| Run as admin             | `sudo`                  | `sudo` (Windows 11 24H2+, opt-in) | `Start-Process pwsh -Verb RunAs`       |
| Command history          | `history`               | `doskey /history`               | `Get-History` (`history`)                |
| Sleep/delay              | `sleep 5`               | `timeout /t 5`                  | `Start-Sleep -Seconds 5`                 |
 
---
 
## 8. Control Structures
 
In CMD scripts use `%%i`; at the interactive prompt use `%i`.
 
|                                    | bash                                 | Batch/Cmd                          | PowerShell                                   |
| ---------------------------------- | ------------------------------------ | ---------------------------------- | -------------------------------------------- |
| If statement                       | `if [ cond ]; then ... fi`           | `if cond ( ... )`                  | `if (cond) { ... }`                          |
| If/else                            | `if ...; then ...; else ...; fi`     | `if cond ( ... ) else ( ... )`     | `if (cond) {...} else {...}`                 |
| Equal (numeric)                    | `-eq`                                | `EQU`                              | `-eq`                                        |
| Not equal (numeric)                | `-ne`                                | `NEQ`                              | `-ne`                                        |
| Greater than                       | `-gt`                                | `GTR`                              | `-gt`                                        |
| Less than                          | `-lt`                                | `LSS`                              | `-lt`                                        |
| String equal                       | `=` / `==` (in `[[ ]]`)              | `==`                               | `-eq` (case-insensitive, `-ceq` for exact)   |
| Logical AND                        | `&&`                                 | nested `if`                        | `-and`                                       |
| Logical OR                         | `\|\|`                               | *(no native)*                      | `-or`                                        |
| Logical NOT                        | `!`                                  | `NOT`                              | `-not` / `!`                                 |
| Case/switch statement              | `case $x in ... esac`                | *(no native: `if`/`goto`)*         | `switch ($x) { ... }`                        |
| For loop (list)                    | `for i in 1 2 3; do ...; done`       | `for %%i in (1,2,3) do ...`        | `foreach ($i in 1,2,3) {...}`                |
| For loop (counted)                 | `for i in {1..5}; do ...; done`      | `for /l %%i in (1,1,5) do ...`     | `for ($i=1; $i -le 5; $i++) {...}`           |
| For loop (files)                   | `for f in *.txt; do ...; done`       | `for %%f in (*.txt) do ...`        | `foreach ($f in Get-ChildItem *.txt) {...}`  |
| While loop                         | `while [ cond ]; do ...; done`       | *(no native: `goto`)*              | `while (cond) {...}`                         |
| Loop over piped input              | `cmd1 \| while read -r x; do ...; done` | `for /f %%x in ('cmd1') do ...` | `cmd1 \| ForEach-Object { ... }` (`%`)       |
| Filter piped input                 | `cmd1 \| grep pattern`               | `cmd1 \| findstr pattern`          | `cmd1 \| Where-Object { ... }` (`?`)         |
| "Current item" inside a pipe block | n/a                                  | n/a                                | `$_`                                         |
| Increment variable                 | `((i++))` or `i=$((i+1))`            | `set /a i+=1`                      | `$i++`                                       |
 
---
 
## 9. Scripts
 
|                               | bash                           | Batch/Cmd              | PowerShell                             |
| ----------------------------- | ------------------------------ | ---------------------- | -------------------------------------- |
| Script file extension         | `.sh`                          | `.bat` / `.cmd`        | `.ps1`                                 |
| First line / setup            | `#!/usr/bin/env bash`          | `@echo off`            | *(may need `Set-ExecutionPolicy`)*     |
| Make executable               | `chmod +x script.sh`           | *(not needed)*         | *(not needed on Windows)*              |
| Function definition           | `name() { ... }`               | `:label ... goto :eof` | `function Name { ... }`                |
| Call function                 | `name arg1 arg2`               | `call :label arg1`     | `Name -Arg1 val`                       |
| Return a value                | `return N` (status only)       | `exit /b N`            | `return $value` (plus any uncaptured output) |
| Script arguments              | `$1`, `$2`, `"$@"`, `$#`       | `%1`, `%2`, `%*`       | `$args[0]`, `$args`, or `param()`      |
| Read user input               | `read -r var`                  | `set /p var=`          | `Read-Host`                            |
| Include/source another script | `source file.sh` / `. file.sh` | `call file.bat`        | `. .\file.ps1`                         |
| Config/profile file           | `.bashrc` / `.bash_profile`    | *(no direct equivalent)* | `$PROFILE`                           |
 
---
 
## 10. Data Structures
 
|                      | bash                    | Batch/Cmd            | PowerShell              |
| -------------------- | ----------------------- | -------------------- | ----------------------- |
| Arrays               | `arr=(a b c)`           | *(no native arrays)* | `$arr = @('a','b','c')` |
| Array access         | `${arr[0]}`             | *(n/a)*              | `$arr[0]`               |
| String concatenation | `"$a$b"`                | `set c=%a%%b%`       | `$a + $b` or `"$a$b"`   |
| String length        | `${#str}`               | *(no native)*        | `$str.Length`           |
| Substring            | `${str:0:3}`            | `%str:~0,3%`         | `$str.Substring(0,3)`   |
| Integer arithmetic   | `$((1+2))`              | `set /a 1+2`         | `1+2`                   |
 
---
 
## 11. Errors
 
|                      | bash                                | Batch/Cmd                 | PowerShell                                     |
| -------------------- | ----------------------------------- | ------------------------- | ---------------------------------------------- |
| Last exit/error code | `$?`                                | `%ERRORLEVEL%`            | `$?` / `$LASTEXITCODE`                         |
| Handle a failure     | `cmd \|\| handle`, `trap ... ERR`   | `cmd \|\| handle`         | `try { ... } catch { ... }` (terminating errors; add `-ErrorAction Stop`) |
| Stop on first error  | `set -euo pipefail` (has caveats)   | `cmd \|\| exit /b 1`      | `$ErrorActionPreference = 'Stop'`              |
 
