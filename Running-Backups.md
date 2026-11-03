Once you have a valid `backup.psd1` file, you can use the same commands every time you want to back up your files.

## A normal backup

Enter:

```powershell
Backup-MyFiles -ConfigPath './backup.psd1'
```

You can also give the complete path, which is useful when you run a backup from another folder:

```powershell
Backup-MyFiles -ConfigPath 'C:\BackupConfig\backup.psd1'
```

Each run creates a new timestamped folder inside `TargetFolder`. It does **not** update an earlier snapshot in place.

## Preview first: `-Test`

Enter:

```powershell
Backup-MyFiles -ConfigPath './backup.psd1' -Test
```

`-Test` means **no changes to the filesystem** by the backup operation. PsMyBackup scans folders and calculates planned file counts and sizes. It does not create a backup folder, lock file, report, manifest, or temporary write test file; it also does not hash file contents. If disk-space checking is enabled, available disk space can still be queried.

A preview may include a **planned snapshot path**. That folder is not created.

## Alternative preview: `-WhatIf`

Enter:

```powershell
Backup-MyFiles -ConfigPath './backup.psd1' -WhatIf
```

This uses PowerShell's standard preview feature. For everyday use, `-Test` is the clearest option.

## Keep Windows awake during a backup: `-PreventSleep`

On Windows, you can prevent **automatic idle sleep** while a real backup is running:

```powershell
Backup-MyFiles -ConfigPath './backup.psd1' -PreventSleep
```

The switch is **optional and off by default**. It is a command parameter, not a setting in `backup.psd1`. PsMyBackup uses the Windows API `SetThreadExecutionState` and releases the execution-state request when the backup finishes, even if it fails. This does not require administrator privileges or change your Windows power plan.

+ **Windows:** Supported for real backups; the display can still turn off normally.
+ **Linux:** Not supported. A real backup with `-PreventSleep` reports an error; omit the switch.
+ **`-Test` / `-WhatIf`:** No sleep-prevention request is made during a preview.

> [!IMPORTANT]
> `-PreventSleep` does **not** prevent a user-initiated shutdown or sleep, reliably override laptop-lid actions, or disable USB selective suspend and an external drive's own power-saving behavior. It cannot protect against a disconnected or failing backup drive.

## See a readable summary

Enter:

```powershell
$result = Backup-MyFiles -ConfigPath './backup.psd1'
$result.Status
$result.SnapshotPath
$result.ReportText
```

The `$result` variable stores the outcome for the current PowerShell session. It is not a file on disk.

The most useful result values are:

Name | Meaning
---- | ---
`Status` | `SUCCESS`, `PARTIAL`, or `FAILED`
`SnapshotPath` | Full path to the new backup folder, or a proposed path in a preview
`FilesCopied` | Number of files successfully copied
`FilesPlanned` | Number of files scheduled for copying
`BytesCopied` | Number of data bytes copied
`Ignored` | Entries excluded by ignore patterns
`LinksSkipped` | Links and junctions skipped during traversal
`Errors` | Number of reported errors
`Retries` | Additional copy attempts made
`RetentionDeleted` | Old snapshots actually deleted by retention
`ReportText` | Readable report text; available even during a preview

## Understanding the result

Result | What to do
------ | ---
`SUCCESS` | Check that the new snapshot contains what you expect; occasionally test restoring a file
`PARTIAL` | Open the report and find which files or operations had errors; do not assume all data was protected
`FAILED` | Investigate the cause; the snapshot may be incomplete and should not be relied on

Some configuration errors stop execution immediately before a result is produced. A `FAILED` result also produces a PowerShell error record; how the terminal displays it depends on your error-handling preferences.

## Show additional details in the terminal

Enter:

```powershell
Backup-MyFiles -ConfigPath './backup.psd1' -Verbose
```

The `-Verbose` option prints more information while the backup runs. It does not change the configured copy or retention behavior.

## Where is the report?

After a normal run, open:

```text
<TargetFolder>/<dated-snapshot>/backup-report.txt
```

For example, on Windows:

```text
D:\Backups\2026-10-28_15-30-00-123\backup-report.txt
```

PsMyBackup also saves `backup-status.json`. If enabled, it saves `backup-manifest.json`. See [[Verifying Backups and Reading Reports|Verification-and-Reports]].

## Can I run two backups at once?

PsMyBackup uses an exclusive lock for each destination folder to prevent two normal backup runs from writing there simultaneously. If another backup holds the lock, the second run can fail. **Do not delete the `.psmybackup.lock` file to work around this.** The file may remain on disk even after the backup finishes; that is intentional.

Read-only previews do not acquire this lock.

## Can I run a backup regularly?

Yes. See [[Scheduling Backups|Scheduling-Backups]] for a simple Windows Task Scheduler or Linux cron setup.

---

[[Home]] · [[Verification and Reports|Verification-and-Reports]] · [[Troubleshooting]]
