**Restore** means putting a file back from a backup after it was deleted, changed, or lost. PsMyBackup stores normal files and directories, so restoring is straightforward.

**There is no built-in `Restore-MyFiles` command.** You restore files yourself using your file manager or ordinary copy commands.

## Restore one file

Suppose a backup contains:

```text
D:\Backups\2026-10-28_15-30-00-123\Documents\letters\invoice.pdf
```

To restore that file on Windows:

1. Open the dated backup folder in File Explorer.
2. Open `Documents`, then `letters`.
3. Find `invoice.pdf`.
4. Copy it to a **different folder first**, such as `C:\RestoreTest`.
5. Open the copy and confirm that it is the version you need.
6. Only then copy it to the original location, if necessary.

Using a different folder for the first restoration helps you avoid accidentally overwriting a newer, still-useful file.

## Restore a folder

You can copy an entire folder from the snapshot in the same way. For example, copy the snapshot's `Documents\letters` folder to a temporary folder, inspect it, and then choose which files to put back.

A snapshot's top-level source name is the name from `Sources[].Name`, **not necessarily the original folder's name**. For example:

```powershell
@{ Name = 'SchoolFiles'; Path = 'C:\Users\Alice\Documents' }
```

produces a folder named `SchoolFiles` inside the dated snapshot.

## Restore using PowerShell (optional)

You can also use a copy command. Example for Windows:

```powershell
Copy-Item `
    -LiteralPath 'D:\Backups\2026-10-28_15-30-00-123\Documents\letters\invoice.pdf' `
    -Destination 'C:\RestoreTest\invoice.pdf'
```

This assumes the `C:\RestoreTest` folder already exists. Substitute the actual snapshot and destination paths.

For a whole folder, you can use `Copy-Item -Recurse`, but check the source and destination carefully to avoid overwriting existing data. Beginners may find the file manager safer for a large restore.

## Which snapshot should I use?

The newest snapshot is not always the right one. For example, if a file was accidentally deleted yesterday and you ran a backup today, the newest snapshot might not contain the file.

Look at older dated folders until you find a copy from **before** the unwanted change. Open that file and confirm its contents.

## What about a `PARTIAL` or `FAILED` snapshot?

Files copied before an error may still exist and be readable. However, **do not assume the snapshot is complete**. Read `backup-report.txt`, check `backup-status.json`, and inspect the individual files you want to restore.

If a snapshot's status is `Running`, the backup may have been interrupted. Treat it as incomplete until you have checked it manually.

## Practice restoring before you need to

Once you have completed your first backup, choose one unimportant file and restore it to a test folder. Confirm that it opens successfully. This is the easiest way to discover path, permission, or storage problems before an emergency.

## What cannot be restored automatically?

PsMyBackup is a folder-copy tool. It does not provide one-click system recovery, application/database recovery, or automatic restoration of access-control permissions and ownership. Some application data may need application-specific backup procedures. See [[Important Limitations|Limitations-and-Safety]].

---

[[Home]] · [[Verification and Reports|Verification-and-Reports]] · [[Limitations and Safety|Limitations-and-Safety]]
