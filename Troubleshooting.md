If a backup does not work as expected, start with the simplest checks: the configuration file, the folder paths, and the latest report. This page covers common problems without requiring programming knowledge.

## First: run a preview

```powershell
Backup-MyFiles -ConfigPath './backup.psd1' -Test
```

If this fails, the problem is often in the configuration or source paths. Fix it before attempting another real backup.

If a real backup already ran, open `backup-report.txt` inside its dated snapshot folder. Look for messages containing `ERROR`, `FATAL`, `Failed`, or `skipped`.

## “Backup-MyFiles is not recognized”

PsMyBackup may not be installed or loaded in your current PowerShell session.

```powershell
Import-Module PsMyBackup
Get-Command Backup-MyFiles
```

If the module is not installed, see [[Installation]]. Confirm that your terminal is PowerShell **7**, not Windows PowerShell 5.1.

## “Cannot find backup.psd1”

The command assumes `./backup.psd1` is in your **current terminal folder**. You can avoid confusion by supplying the full path:

```powershell
Backup-MyFiles -ConfigPath 'C:\BackupConfig\backup.psd1' -Test
```

On Linux, use the appropriate `/home/...` path.

## “Configuration requires Version = '1.0.0'”

Open your `backup.psd1` and ensure it contains:

```powershell
Version = '1.0.0'
```

Use the string `'1.0.0'`. This setting belongs inside the outer `@{ ... }` block.

## “Unknown setting” or “must be a Boolean/integer”

Check the spelling and type of the setting. For example:

```powershell
Enabled = $true       # correct
Enabled = 'true'      # incorrect
KeepLast = 10         # correct
KeepLast = '10'       # incorrect
```

All supported settings are listed in [[Configuration Reference|Configuration-Reference]].

## “Missing or inaccessible source”

Check that every `Sources[].Path` points to a real folder and that your account can read it. External drives may not be connected; network folders may not be mounted.

The default `Policies.MissingSource = 'fail'` stops the run. Setting it to `'skip'` allows the run to continue, but the result may become `PARTIAL` and the missing data will **not** be backed up. Fixing the folder path is generally better.

## “Source overlaps target”

The destination must not be inside a source folder, and a source must not be inside the destination. Otherwise the backup could try to copy its own snapshots.

For example, **do not** use:

```text
Source: C:\Users\Alice
Target: C:\Users\Alice\Backups
```

Choose a destination outside the entire source tree, ideally on another disk.

## “Refusing path containing a symbolic link or junction”

PsMyBackup rejects linked source or target paths, including linked parent folders. This avoids unintentional redirection into other locations.

Choose a direct, non-linked path. If you are not sure whether a folder is a link, ask someone familiar with the system rather than deleting or replacing it blindly.

Links encountered **inside** a source folder are skipped; their contents are not copied.

## “Access denied” or “Permission denied”

The account running PowerShell must be allowed to read the source and write the destination. Check the actual folder permissions and whether another program has locked the file.

On Windows, antivirus software or controlled-folder access may block writes. On Linux, mounted-drive ownership or permissions may be responsible.

## “Cannot acquire exclusive PsMyBackup lock”

Another backup may be using the same destination. Wait for it to finish and try again. Check Task Scheduler or cron for overlapping scheduled runs.

You may see a file named `.psmybackup.lock` in the destination. **Leave it in place.** PsMyBackup deliberately keeps this file even after releasing the lock; deleting it can undermine concurrency protection on some systems.

## “Not enough free space”

Check that the destination drive has enough room for a **new complete copy** of the included files. PsMyBackup creates full dated snapshots; it is not an incremental backup program.

If you enabled `Preflight.CheckDiskSpace`, the estimate also applies `MinimumFreeBytes`. The estimate cannot guarantee that enough space remains throughout the run.

## Copy or verification failed

A file may be unreadable, locked, changing while copied, or on failing storage. Read the report for its path and error. Close programs that are editing it, then run the backup again.

For occasional temporary failures, you can configure a couple of additional attempts:

```powershell
Policies = @{
    RetryCount = 2
    RetryDelayMilliseconds = 1000
}
```

This is a **section inside the configuration**, not a complete file. Retries cannot solve permanent permission problems or a missing disk.

## The result is `PARTIAL`

A `PARTIAL` backup completed but reported one or more non-fatal problems. The report identifies affected files or actions. Do not interpret `PARTIAL` as “all files backed up successfully.” Fix the problem and run again.

## The result is `FAILED`

A fatal problem occurred. Some copied files may remain in the snapshot, but the snapshot may be incomplete. Read the error and report. Repeat the backup after fixing the cause; do not manually change `backup-status.json` to pretend that the snapshot is complete.

## Old snapshots were not deleted

Check all of the following:

- `Retention.Enabled` is set to `$true` in your configuration.
- The most recent backup was a real backup (not a dry run) and completed with `SUCCESS`. Automatic deletion is performed only after a successful backup.
- The snapshots meet the configured retention criteria. When both `KeepLast` and `MaxAgeDays` are active, a snapshot must be older than the configured age limit **and** outside the `KeepLast` protection window.
- The directories are recognized as valid PsMyBackup snapshots. Their names must follow the expected naming convention, and their `backup-status.json` files must contain the correct format identifier (`PsMyBackup.Snapshot`), a supported schema version (`1.0.x`), a valid snapshot ID, and a matching snapshot path. Arbitrary directories and snapshots with unsupported or older status formats are excluded.
- The snapshot status permits deletion. By default, only `Completed` snapshots are eligible. Set `Retention.IncludeNonSuccessful = $true` to also consider `Partial` and `Failed` snapshots. Snapshots marked `Running` are never eligible.
- The snapshot directory and its contents contain no symbolic links, junctions, or other reparse points. Filesystem access or permission errors can also prevent deletion.

> [!NOTE]
> PsMyBackup applies conservative retention rules. Snapshots that cannot be safely recognized or deleted are preserved rather than forcibly removed.


See [[Retention]] for full rules. A snapshot that was interrupted with `Running` status is not selected for automatic deletion.

## `-PreventSleep` is not supported on this platform

`-PreventSleep` is an optional **Windows-only** parameter. Remove it when running a real backup on Linux. The switch does nothing during `-Test` or `-WhatIf` previews.

If a Windows computer or an external USB backup drive becomes unavailable despite `-PreventSleep`, remember that it only prevents automatic system idle sleep. It does not control laptop-lid actions, USB selective suspend, or a drive enclosure's own power management. Check the power and connectivity of the destination drive. See
[[Running Backups|Running-Backups]] and [[Limitations and Safety|Limitations-and-Safety]].

## A scheduled backup does not start

Try `run-backup.ps1` manually first. Check that the scheduler uses PowerShell 7, that its paths are absolute, and that it runs as an account with the required permissions. A drive or network connection visible in your interactive session might not be visible to a background job.

## Still stuck?

If the error remains, report it through the [GitHub Issue Tracker](https://github.com/openpotato/psmybackup/issues). Include the PsMyBackup version, PowerShell version, operating system, the exact error text, and a **sanitized** configuration. Remove private paths, names, and any secrets before posting logs publicly.

---

[[Home]] · [[Running Backups|Running-Backups]] · [[Limitations and Safety|Limitations-and-Safety]]
