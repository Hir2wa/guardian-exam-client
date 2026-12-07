# IDEAMS exam apps for Windows

Downloads for students taking exams on AUCA's IDEAMS exam platform (`https://examguard.auca.ac.rw`). This repository holds installers only; the source code lives elsewhere.

What you need depends on the kind of exam your lecturer has set:

| Exam type | You need |
|---|---|
| **Desktop exam** (coding in VS Code or another IDE) | The **IDEAMS desktop app** |
| **Web exam** (in Chrome or Edge) | The **Guardian Exam** browser extension and **Guardian Check** |

## IDEAMS desktop app

**[Download the latest version](https://github.com/Hir2wa/guardian-exam-client/releases/latest)**: get `IDEAMS_<version>_x64-setup.exe`. The `.msi` is the same app, for IT departments.

1. Run the installer. Windows may show **"Windows protected your PC"**, because the app isn't code-signed yet. Click **More info → Run anyway**.
2. Open **IDEAMS** from the Desktop or the Start menu. It asks for administrator rights every time; this is required.
3. Sign in, enter the exam code from your lecturer, and follow the on-screen checks.

Before the exam, install the IDE and tools your exam needs (for example VS Code, Node.js, Java and PostgreSQL), and close other apps.

## Web exams: Guardian Check and the extension

**[Download Guardian Check](https://github.com/Hir2wa/guardian-exam-client/releases/tag/guardian-check-v0.4.0)**: get `GuardianCheck-<version>.exe`.

1. Run it. Windows may show the same **"Windows protected your PC"** warning: click **More info → Run anyway**.
2. A window says **Guardian Check is installed**. Press Enter. No administrator rights are needed.
3. Restart Chrome or Edge.

Guardian Check runs only during a web exam, when the Guardian Exam extension starts it.

**The extension** will be available from the Chrome Web Store and Edge Add-ons. Until then, testers can load the zip from the same release: unzip it, open `chrome://extensions` (or `edge://extensions`), turn on **Developer mode**, and click **Load unpacked**.

**To uninstall Guardian Check**, run this in PowerShell:

```powershell
& "$env:LOCALAPPDATA\Guardian Check\guardian-check.exe" --uninstall
```

## Requirements

- Windows 10 or 11, 64-bit.
- A working camera, for exams that use it.
- An internet connection for the whole exam.

## Check your download

Each release includes a `SHA256SUMS` file. To check a download isn't corrupted, compare its hash with the one listed there:

```powershell
Get-FileHash .\<downloaded file> -Algorithm SHA256
```

## Known limitations

- **AUCA campus network:** the exam site isn't reachable from campus yet, pending a network change by IT. Off campus works.
- **Antivirus** may block or quarantine the apps, mainly on company-managed laptops, until they are code-signed. Use a personal or lab PC.

See each release's notes for issues specific to that version.

## Problems during an exam

Tell your lecturer straight away. Include your student number, the exam code, the time, and a screenshot of any error.
