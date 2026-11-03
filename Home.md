## Introduction

**PsMyBackup** is a PowerShell 7.5 module that copies your chosen folders into a new, timestamped backup folder each time you run it. The copies are ordinary files and folders: you can open them with File Explorer or your normal file manager, without a special restore program.

## What can it do?

+ Back up one or several folders in a single run.
+ Keep separate timestamped copies, called **snapshots**, rather than overwriting previous backups.
+ Exclude unwanted files and folders using configurable ignore patterns.
+ Verify copied files by size or using the stronger SHA-256 checksum.
+ Preview a backup without creating, modifying, or deleting files.
+ Generate a readable backup report and optionally a detailed JSON manifest.
+ Optionally delete older backups using rules you control; **automatic deletion is off by default**.
+ On Windows, optionally prevent automatic idle sleep while a backup runs using `-PreventSleep`.
+ Work with PowerShell 7.5 or later on Windows and Linux.

## Start here

1. **[[Installation]]** — Install PowerShell and PsMyBackup.
2. **[[Quick Start|Quick-Start]]** — Create a configuration file and make your first backup.
3. **[[Running Backups|Running-Backups]]** — Run previews, read the result, and choose when to back up.
4. **[[Restoring Files|Restoring-Files]]** — Get files back when you need them.

## Learn more

Topic | What you will learn
----- | ---
[Configuration Reference](Configuration-Reference) | Every supported setting, its default, and an example
[Example Configurations](Example-Configurations) | Ready-to-edit Windows, and Linux examples
[Excluding Files and Folders](Excluding-Files-and-Folders) | How to leave out temporary folders and unwanted files
[Verifying Backups and Reading Reports](Verification-and-Reports) | What the checks and result messages actually mean
[Keeping and Deleting Old Backups](Retention) | How automatic cleanup works, and how to use it safely
[Scheduling Backups](Scheduling-Backups) | Run backups automatically on a schedule
[Troubleshooting](Troubleshooting) | Solutions to common problems
[Limitations and Safety](Limitations-and-Safety) | What the tool does **not** protect against
[Glossary](Glossary) | Plain-language explanations of common terms

## What does a backup look like?

If you back up a folder named `Documents` to `D:\Backups`, you will see something like:

```text
D:\Backups\
├── .psmybackup.lock
└── 2026-10-28_15-30-00-123\
    ├── Documents\
    │   ├── letters\
    │   ├── photo.jpg
    │   └── notes.txt
    ├── backup-status.json
    └── backup-report.txt
```

The date and time in the folder name tell you when that backup was made. The `Documents` folder holds your files. The `backup-report.txt` file tells you what happened.

> [!IMPORTANT]
> **PsMyBackup** is a file-copy backup tool. It does not encrypt backups or create filesystem-level snapshots. Files that are being modified during a backup may not be copied consistently.
>
> Store your backups in a secure location, maintain additional copies where appropriate, and regularly test that your data can be restored successfully. Read [[Limitations and Safety]] before relying on PsMyBackup to protect important data.

## Releases

+ [PowerShell Gallery package](https://www.powershellgallery.com/packages/PsMyBackup)
+ [Changelog](https://github.com/openpotato/psmybackup/blob/develop/CHANGELOG.md)

---

**Next:** [[Installation]] → [[Quick Start|Quick-Start]]
