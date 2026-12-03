# Install Ubuntu on Windows 11 with WSL 2: Beginner Walkthrough

> **Documentation lab:** A reproducible setup guide based on a successful Windows 11 laptop installation in December 2026. This documents system checks, WSL/Ubuntu setup, troubleshooting, resource limits, and development-tool installation. Commands are explained for new Linux users.
>
> **Scope:** Windows 11 + Ubuntu command-line environment through WSL 2 (not dual-booting, replacing Windows, or installing Ubuntu Desktop). Screenshots of personal account paths are intentionally omitted for privacy.

## Goals and prerequisites

After following this guide, you should be able to:

- Check Windows storage, memory, and hardware virtualization before installing anything.
- Install Windows Subsystem for Linux (WSL) and Ubuntu; identify which terminal runs which commands.
- Create a normal Linux user and check Ubuntu and WSL versions.
- Apply an optional WSL 2 memory limit using the Windows-side `.wslconfig` file.
- Install basic tools for Bash scripts, Git workflows, Python, and documentation work.
- Recognize and resolve common mistakes using the error messages.

**Example tested machine (not a minimum specification):** HP laptop, Intel Core i3-N305, 8 GB RAM, Windows 11 Home, NVMe SSD with about 102 GB free before installation, virtualization enabled. Ubuntu 26.04.1 LTS was installed via WSL 2. Your hardware, distribution version, and output may differ.

**Important:** Save your work before a restart. Do not post account passwords, tokens, full system reports, or unredacted screenshots containing private information in public repositories.

## 1. Check free disk space in Windows

1. Press **Windows + E** to open File Explorer.
2. Open **This PC**.
3. Under **Devices and drives**, find **Local Disk (C:)**.
4. Read the *X GB free of Y GB* label. Alternatively right-click **C:** → **Properties**.
5. Record the *free* amount. The example laptop showed **102 GB free of 237 GB**.

Why: Ubuntu, package downloads, and project files consume storage. There is no single free-space figure that guarantees suitability for all future workloads. Leave additional space for Windows updates and normal applications.

## 2. Check CPU virtualization and resource usage

1. Press **Ctrl + Shift + Esc** to launch **Task Manager**.
2. Choose **Performance** (the graph icon on the left), then **CPU**.
3. Read **Virtualization**: it should say **Enabled** for a normal WSL 2 installation.
4. Choose **Memory** to review RAM use; the example had **8 GB** installed.
5. For unusually high resource usage, choose **Processes**, click **CPU** or **Memory** to sort, and identify large processes. Do not disable security tools or unfamiliar Windows services.

**Tip:** Typing “virtualization” into Task Manager's search box only filters process names. The virtualization status is under **Performance → CPU**.

During the documented setup, CPU usage fluctuated during a Windows restart/update, and memory use initially reached around 90%. After restarting, Windows Update reported **Up to date**. Short-lived background activity does not by itself prove a fault.

## 3. Check Windows Update

Open **Start → Settings → Windows Update**. Complete any pending installations/restarts before enabling WSL, then confirm whether the system reports it is up to date.

## 4. Check WSL from Windows PowerShell

Open **Start → PowerShell** (ordinary PowerShell is fine for reading status).

```powershell
wsl --status
wsl --list --verbose
```

**What these mean:**
- `wsl`: Windows Subsystem for Linux command-line utility.
- `--status`: reports the installed WSL status/configuration.
- `--list` (`-l`): lists installed Linux distributions.
- `--verbose` (`-v`): includes each distribution's running state and WSL version.

**Possible results:**
- *“WSL is not installed”*: install WSL in the next step.
- *“Windows Subsystem for Linux has no installed distributions”*: WSL is present but Ubuntu or another Linux distribution has **not** been installed yet.
- An `Ubuntu` row with `VERSION 2`: Ubuntu is already installed on WSL 2; do not reinstall it.

### Which terminal should I use?

| Windows PowerShell | Ubuntu/Bash terminal |
| --- | --- |
| Prompt resembles `PS C:\Users\<WindowsUser>\>` | Prompt resembles `<LinuxUser>@<Computer>:~$` |
| Use `wsl --install`, `wsl --list --verbose`, `wsl --shutdown`, Windows Notepad | Use `cd`, `pwd`, `lsb_release -a`, `free -h`, `sudo apt` |
| WSL installation can require **Run as administrator** | Most normal Linux commands run as your standard account |

If Bash says `wsl: command not found`, you probably typed a **Windows** command inside **Ubuntu**. Switch to PowerShell instead.

## 5. Install WSL and Ubuntu

Open **Windows PowerShell as Administrator** for initial setup and run:

```powershell
wsl --install -d Ubuntu
```

- `--install`: installs needed WSL components and the selected distribution, if possible.
- `-d Ubuntu`: requests the Ubuntu distribution.

An initial install may enable **Virtual Machine Platform** and report that changes *will not be effective until reboot*. If that happens:

1. Use **Start → Power → Restart**.
2. Open a normal PowerShell window after sign-in.
3. Check the distribution list again:

   ```powershell
   wsl --list --verbose
   ```

4. **If the list says there are no installed distributions**, run the installation again:

   ```powershell
   wsl --install -d Ubuntu
   ```

   It may now download Ubuntu, install it, and launch it.

**Why the second invocation was needed in this lab:** The first invocation installed WSL and enabled the Windows virtualization feature, but the Ubuntu distribution had not yet been installed after reboot. The second invocation installed Ubuntu successfully. Other machines may finish everything in one invocation.

On success you may see messages like *“Distribution successfully installed”*, *“Launching Ubuntu”*, and *“Create a default Unix user account”*.

## 6. Create your Ubuntu user

When Ubuntu prompts:

```text
Create a default Unix user account:
```

Choose a **lowercase** Linux username, for example `linuxstudent`. Use letters, digits, hyphens, or underscores under the prompt's rules. An all-uppercase name caused an *“Invalid username”* error in this lab; entering a lowercase name resolved it.

Create and confirm a Linux password. **Nothing appears while you type the password**. This is normal. Never put a password in project documentation or screenshots.

Ubuntu may ask whether to send optional anonymous platform metrics to Canonical. Enter **y** to opt in or **n** to decline. Either choice permits normal operation.

## 7. Verify Ubuntu version and home directory

Run these commands in **Ubuntu**, not Windows PowerShell:

```bash
lsb_release -a
cd ~
pwd
```

**Explanation:**
- `lsb_release -a`: displays Linux distribution identification and release details (if the utility is available).
- `cd`: changes directory.
- `~`: expands to your Linux account's home directory.
- `pwd`: prints the current directory.

The documented result was **Ubuntu 26.04.1 LTS**, codename **resolute**, and a home directory resembling `/home/<LinuxUser>`.

**Avoid this easy typo:** `cd -` (dash) means “return to the previous directory,” while `cd ~` (tilde) means “go home.” If `cd -` produces `bash: cd: OLDPWD not set`, use `cd ~`; no reinstall is needed.

Sometimes Ubuntu opens in `/mnt/c/Users/<WindowsUser>`, which is the **Windows C: drive mounted in Linux**. Prefer `/home/<LinuxUser>` for Linux development files and scripts.

In **Windows PowerShell**, independently confirm:

```powershell
wsl --list --verbose
```

Expected: `Ubuntu` appears with `VERSION 2`. `Running` or `Stopped` is normal depending on whether the Linux session is open.

## 8. Optional: limit WSL memory on a lower-RAM laptop

This example machine has **8 GB RAM** and was using considerable memory in Windows. For lightweight Bash, Git, and documentation exercises, we used a **2 GB WSL memory cap**. This is a *personal lab setting*, **not** a universal WSL recommendation. Larger builds, containers, or heavy IDEs may need more memory.

In **Windows PowerShell**, not Ubuntu:

```powershell
notepad $env:USERPROFILE\.wslconfig
```

- `notepad`: opens Windows Notepad.
- `$env:USERPROFILE`: expands to the current Windows user's profile folder.
- `\.wslconfig`: is a **Windows-side** file holding WSL 2 VM-wide settings.

If asked to create the file, choose **Yes**. The **entire file** should contain exactly these lines:

```ini
[wsl2]
memory=2GB
processors=4
swap=1GB
```

**Meaning of each setting:**
- `[wsl2]`: identifies the configuration section.
- `memory=2GB`: caps RAM available to the WSL 2 virtual machine.
- `processors=4`: limits the virtual machine to four logical processors.
- `swap=1GB`: sets swap capacity to one gigabyte; swap uses disk-backed space when needed.

Save the file as **.wslconfig**, **not** `.wslconfig.txt`. Never include the Markdown language label `ini`, code fence characters, or a literal `</> INI` line in the actual file.

Apply changes in **Windows PowerShell**:

```powershell
wsl --shutdown
wsl -d Ubuntu
```

- `wsl --shutdown`: stops WSL virtual machines so configuration changes can take effect. It does **not** uninstall Ubuntu or erase your files.
- `wsl -d Ubuntu`: launches the installed Ubuntu distribution.

Then, in **Ubuntu**:

```bash
free -h
```

- `free`: displays memory and swap information.
- `-h`: shows human-readable units.

The documented lab verification showed approximately **1.9 GiB total memory**, **1.0 GiB swap**, and about **421 MiB memory used** at the moment of testing. Exact usage varies.

### Troubleshooting: “Invalid key name ... .wslconfig:1”

The line number points to the problematic first line of the Windows configuration file. Open `.wslconfig` in Notepad and check for stray text, accidental Markdown labels, typoed brackets, or unexpected content before `[wsl2]`. Save the corrected file, run `wsl --shutdown` in PowerShell, and launch Ubuntu again.

In this lab, the first line of the editor contained an extra `INI` label above `[wsl2]`. Removing that line corrected the error.

## 9. Update Ubuntu package information and install development tools

Run these commands in the **Ubuntu terminal**:

```bash
cd ~
sudo apt update
sudo apt install -y git python3 python3-pip python3-venv
```

**What each part does:**

| Command / argument | Meaning |
| --- | --- |
| `sudo` | Runs the following command with administrator privileges after verifying your Linux password. Use only for trusted commands. |
| `apt` | Ubuntu's package management command. |
| `apt update` | Refreshes the list of packages available from configured repositories; it **does not** upgrade all installed packages. |
| `apt install` | Installs the named packages. |
| `-y` | Automatically answers “yes” to installation prompts; use only when you're confident about the requested packages. |
| `git` | Tracks source/documentation versions and works with Git repositories. |
| `python3` | Python 3 interpreter. |
| `python3-pip` | Python package installation tool. |
| `python3-venv` | Creates isolated Python virtual environments. |

The Git/Python package installation was completed successfully in this documented setup. **Sphinx was not installed yet**; it can be installed later inside a project-specific Python virtual environment when creating the documentation site.

Optional non-destructive checks:

```bash
git --version
python3 --version
python3 -m pip --version
```

## 10. Command quick reference

| Where | Command | Purpose |
| --- | --- | --- |
| Windows PowerShell | `wsl --status` | Show WSL state |
| Windows PowerShell | `wsl --list --verbose` | List installed distributions, status, WSL version |
| Windows PowerShell (admin for initial setup) | `wsl --install -d Ubuntu` | Install Ubuntu via WSL |
| Windows PowerShell | `notepad $env:USERPROFILE\.wslconfig` | Edit global WSL 2 resource limits |
| Windows PowerShell | `wsl --shutdown` | Stop WSL so resource changes apply |
| Windows PowerShell | `wsl -d Ubuntu` | Launch Ubuntu |
| Ubuntu Bash | `lsb_release -a` | Identify Ubuntu release |
| Ubuntu Bash | `cd ~` | Go to Linux home folder |
| Ubuntu Bash | `pwd` | Show current folder |
| Ubuntu Bash | `free -h` | Inspect RAM and swap |
| Ubuntu Bash | `sudo apt update` | Refresh package lists |
| Ubuntu Bash | `sudo apt install -y git python3 python3-pip python3-venv` | Install development basics |

## 11. Validation checklist

- [ ] Windows storage checked and sufficient space reserved
- [ ] Task Manager → Performance → CPU shows virtualization enabled
- [ ] Windows Update checked
- [ ] WSL installed; Ubuntu listed by `wsl --list --verbose`
- [ ] Ubuntu shown as **VERSION 2**
- [ ] Ubuntu user/password created without exposing credentials
- [ ] `lsb_release -a` identifies the installed Ubuntu release
- [ ] `cd ~` and `pwd` confirm the Linux home directory
- [ ] Optional `.wslconfig` applied without errors
- [ ] `free -h` shows expected memory/swap totals
- [ ] `sudo apt update` and Git/Python package installation completed
- [ ] Future work will be saved under the Linux home directory
- [ ] Personal identifiers redacted before posting any terminal screenshots

## 12. What comes next?

A natural follow-up is a **Bash system health and automated reporting** project with a tested script, usage guide, troubleshooting notes, and validation evidence. Keep that project separate from the installation guide so readers can reproduce setup without needing the project itself.

## Official documentation and further reading

- [Microsoft — Install WSL](https://learn.microsoft.com/en-us/windows/wsl/install)
- [Microsoft — Basic WSL commands](https://learn.microsoft.com/en-us/windows/wsl/basic-commands)
- [Microsoft — Advanced WSL configuration (.wslconfig)](https://learn.microsoft.com/en-us/windows/wsl/wsl-config)
- [Microsoft — Set up a WSL development environment](https://learn.microsoft.com/en-us/windows/wsl/setup/environment)
- [Ubuntu — Install Ubuntu on WSL 2](https://ubuntu.com/wsl/docs/latest/howto/install-ubuntu-wsl2/)

---

**Documentation note:** This is a reproduction of a real beginner installation, with explanatory guidance and sanitized example paths. It does not include personal credentials, private terminal screenshots, or a claim that every supported Windows computer will display identical prompts.
