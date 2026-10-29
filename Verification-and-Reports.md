A backup is useful only if it contains the files you need and those files can be opened again. PsMyBackup can perform checks when copying and save information about each run. You should also **occasionally restore and open a file yourself**.

## Three verification modes

Add a `Verification` section to your configuration:

```powershell
Verification = @{ Mode = 'Size' }
```

Mode | What happens | When to choose it
--- | --- | ---
`'None'` | No extra size or content-hash comparison is requested | Only when you deliberately accept less checking
`'Size'` | Compares the source and copied file sizes | Good everyday default
`'Sha256'` | Computes and compares a SHA-256 hash for both copies | Stronger copy-integrity check for important data

SHA-256 is a fingerprint calculated from a file's contents. If two files have different content, their SHA-256 fingerprints will almost certainly differ. This check takes extra time because the files must be read again.

For `'Size'` and `'Sha256'`, PsMyBackup also checks whether the source file's size or modification time changed during copying. This helps detect files that were changed while the backup was running, but it is **not a substitute for a filesystem snapshot**.

You can choose a different mode for an individual source:

```powershell
Sources = @(
    @{
        Name = 'Important'
        Path = 'C:\Important'
        Verification = @{ Mode = 'Sha256' }
    }
)
```

## Files in each snapshot

A completed snapshot normally includes:

```text
2026-10-28_15-30-00-123/
├── Documents/
├── Pictures/
├── backup-status.json
└── backup-report.txt
```

If you enabled `Manifest`, it also contains `backup-manifest.json`.

### `backup-report.txt`: the human-readable report

Open this in a text editor. It contains:

- When the backup started and finished.
- Whether the run was `SUCCESS`, `PARTIAL`, or `FAILED`.
- The source and snapshot paths.
- Planned and copied file counts and sizes.
- Ignored entries, skipped links, errors, and retries.
- One summary for each source.
- Any planned or completed retention deletions.
- A chronological log of messages and problems.

If a backup is not successful, **start with this file**.

### `backup-status.json`: the machine-readable status

This is a text file containing structured data, intended mainly for other programs. You can open it in a text editor. Its internal lifecycle status is typically one of these:

Status in JSON | Meaning
--- | ---
`Running` | Backup started but has not been finalized; it may have been interrupted
`Completed` | Backup finished without reported errors (`SUCCESS`)
`Partial` | Backup finished with non-fatal errors (`PARTIAL`)
`Failed` | A fatal error occurred (`FAILED`)

Do not assume a folder containing only some files is complete. Check its status and report.

### `backup-manifest.json`: optional file list

To enable it:

```powershell
Manifest = @{
    Enabled = $true
    IncludeHashes = $false
}
```

The manifest records copied-file entries such as a relative path, file size, and modification time. Set `IncludeHashes = $true` to also include SHA-256 fingerprints:

```powershell
Manifest = @{
    Enabled = $true
    IncludeHashes = $true
}
```

This can take longer, even when the regular verification mode is `'Size'`. It is **not** a backup encryption feature, a replacement for the actual files, or a built-in restore mechanism.

## Check a backup manually

After the first real backup:

1. Open the new dated folder.
2. Confirm that the expected source folders are present.
3. Open `backup-report.txt` and check for errors.
4. Open a few files inside the backup, such as a picture, document, or PDF.
5. **Copy a file from the backup to a temporary restore-test folder** and open the restored copy.

Repeat this occasionally. A successful hash check at backup time does not guarantee that a disk will remain healthy months later.

## During a dry run

You can display the planned report, but no report file is written:

```powershell
$result = Backup-MyFiles -ConfigPath './backup.psd1' -Test
$result.ReportText
```

The preview reads directory information but does not hash file contents or copy files.

---

[[Home]] · [[Running Backups|Running-Backups]] · [[Restoring Files|Restoring-Files]]
