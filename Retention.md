Every successful PsMyBackup run creates a new dated snapshot folder. Over time, these folders can consume a lot of storage space.

> [!IMPORTANT]
> **Retention** is the optional feature that deletes some older snapshots automatically. This page is important because **deletion cannot be undone by PsMyBackup**.

## First rule: retention is off by default

Without a `Retention` section, or with `Enabled = $false`, PsMyBackup leaves older snapshots alone.

This is the safest starting point. Make several backups and practice a restore before enabling automatic deletion.

## How the two limits work

Example:

```powershell
Retention = @{
    Enabled = $true
    KeepLast = 10
    MaxAgeDays = 30
    IncludeNonSuccessful = $false
}
```

This means:

- Protect the **10 newest eligible snapshots**, even if they are older than 30 days.
- Also protect any eligible snapshot **less than 30 days old**, even when you have more than 10 snapshots.
- Delete an older eligible snapshot **only if both protection rules no longer apply**.
- Normally consider only snapshots marked `Completed`.

For example, if you have 15 completed snapshots, but every one is less than 30 days old, **none qualifies for deletion** under these rules.

### Count-based retention only

```powershell
Retention = @{
    Enabled = $true
    KeepLast = 5
    MaxAgeDays = $null
}
```

This protects the five newest eligible snapshots. Older eligible ones may be deleted after a successful backup, regardless of their age.

### Age-based retention only

```powershell
Retention = @{
    Enabled = $true
    KeepLast = $null
    MaxAgeDays = 60
}
```

This protects eligible snapshots newer than 60 days; it does **not** promise to retain a minimum number of snapshots.

> [!WARNING]
> Setting `KeepLast = 0` or disabling the count limit means fewer snapshots are protected. You must have at least one non-null limit when retention is enabled.

## When does deletion happen?

Deletion is attempted **only following a successful real backup**. If the backup ends in `PARTIAL` or `FAILED`, PsMyBackup does not apply retention deletion for that run.

The newly created successful snapshot is **never deleted by its own run**. The program finalizes its status and writes a preliminary report before attempting to remove older snapshots.

If a deletion fails, the program reports an error and can finish with `PARTIAL` status. The affected old folder may remain, possibly only partly deleted if a filesystem error occurred mid-deletion.

## Which folders may be deleted?

PsMyBackup checks that a folder looks like one of its own snapshots. Among other checks, it requires:

- A matching dated folder name.
- A valid `backup-status.json` identifying the `PsMyBackup.Snapshot` format.
- A matching snapshot path and a valid snapshot identifier.
- A completed status, unless you explicitly include unsuccessful snapshots.
- No symbolic link or junction in the deletion candidate's tree.

Other folders are not intentionally included in retention.

`Running` snapshots are not eligible for automatic retention. By default, `Partial` and `Failed` snapshots are also excluded. You can change this by setting:

```powershell
IncludeNonSuccessful = $true
```

Use this only if you understand that even failed or partially copied backups may then be deleted by retention rules **after a later successful backup**.

## Preview the deletion plan

Always preview after changing retention settings:

```powershell
$result = Backup-MyFiles -ConfigPath './backup.psd1' -Test
$result.RetentionPlanned
$result.ReportText
```

`RetentionPlanned` lists existing snapshots selected by the current preview. **Nothing is deleted during a preview.** The actual list may differ during the next real run because the new snapshot participates in the newest-snapshot count, and time may have passed.

## Check what was actually deleted

After a normal backup:

```powershell
$result = Backup-MyFiles -ConfigPath './backup.psd1'
$result.RetentionDeleted
$result.ReportText
```

`RetentionDeleted` is the number of old snapshot folders that were successfully removed. The report also includes retention messages and any deletion errors.

## Before you enable retention

1. Confirm that your backup destination is correct.
2. Make several backups without retention.
3. Restore some files from an older snapshot.
4. Consider how long you might need an accidentally deleted file.
5. Set conservative limits (for example, `KeepLast = 10` and `MaxAgeDays = 30`).
6. Run `-Test` and examine the planned deletions.
7. Only then set `Enabled = $true` and perform a normal run.

**Keep a separate, independently protected backup** for critical data. A problem affecting the backup disk or account can affect every snapshot at once. PsMyBackup's retention checks are precautions, not protection against a malicious program that can change filesystem paths while a backup runs.

---

[[Home]] · [[Configuration Reference|Configuration-Reference]] · [[Limitations and Safety|Limitations-and-Safety]]
