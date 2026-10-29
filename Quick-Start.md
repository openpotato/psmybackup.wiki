This example backs up **one Documents folder** to a different folder on your computer or an external disk. You only need a terminal and a text editor.

> [!NOTE]
> **Choose the destination carefully.** For an important backup, use a different drive or another suitable storage location. A folder on the same failing disk is not enough protection.

## 1. Make a folder for the settings

Open PowerShell 7 and choose a convenient place to keep your configuration, for example `C:\BackupConfig` on Windows:

```powershell
New-Item -ItemType Directory -Path 'C:\BackupConfig' -Force
Set-Location 'C:\BackupConfig'
```

On Linux, an equivalent example is:

```powershell
New-Item -ItemType Directory -Path '/home/matthias/backup-config' -Force
Set-Location '/home/matthias/backup-config'
```

Replace `matthias` with your actual user name.

## 2. Create `backup.psd1`

Open a plain-text editor (for example Notepad on Windows or nano on Linux) and save a file called **`backup.psd1`** in the folder you just created.

Windows example:

```powershell
@{
    Version = '1.0.0'
    TargetFolder = 'D:\Backups'

    Sources = @(
        @{
            Name = 'Documents'
            Path = 'C:\Users\Matthias\Documents'
        }
    )
}
```

Replace both paths with **real folders on your computer**. For example, `D:\Backups` might be an external disk. Use straight single quotes (`'`) as shown. The folder in `Path` must exist; the target folder can be created by PsMyBackup.

If you use Linux, see [[Example Configurations|Example-Configurations]] for examples with `/` paths.

**What do these four settings mean?**

Setting | Meaning
------- | -------
`Version = '1.0.0'` | Required configuration format version
`TargetFolder` | Where all dated backup folders will be stored 
`Sources` | A list of folders to back up
`Name` and `Path` | The name shown inside each backup, and the real folder to copy

## 3. Preview the backup

Run this in the folder containing `backup.psd1`:

```powershell
Backup-MyFiles -ConfigPath './backup.psd1' -Test
```

This is a **read-only dry run**. PsMyBackup checks the configuration and scans the selected folders, but it **does not create a backup, copy files, write reports, or delete old backups**.

You should see a result with `IsTest` set to `True` and a count of the files and bytes it plans to copy. If the preview reports `FAILED` or `PARTIAL`, investigate before continuing.

For a more readable report:

```powershell
$result = Backup-MyFiles -ConfigPath './backup.psd1' -Test
$result.ReportText
```

## 4. Perform the backup

When the preview looks correct:

```powershell
$result = Backup-MyFiles -ConfigPath './backup.psd1'
$result.Status
$result.SnapshotPath
```

- `SUCCESS`: The backup finished without reported errors.
- `PARTIAL`: Some items or actions failed or were skipped. Read the report.
- `FAILED`: A serious problem stopped the backup. Do not treat this run as a usable backup without inspecting it.

## 5. Open the backup folder

Find the folder shown in `$result.SnapshotPath`. Inside it, you should see `Documents`, your copied files, and `backup-report.txt`.

For Windows, you can open the folder from PowerShell:

```powershell
Invoke-Item $result.SnapshotPath
```

On other systems, open it with your normal file manager.

Check a few important files by opening them. For confidence, try restoring a copy of a file to a **different** folder. See [[Restoring Files|Restoring-Files]].

## 6. Run it again later

Use the same command:

```powershell
Backup-MyFiles -ConfigPath './backup.psd1'
```

A **new dated folder** is created. Previous snapshots remain available. Old snapshots are **not deleted automatically** unless you explicitly enable retention.

## If something goes wrong

See [[Troubleshooting]] or open the `backup-report.txt` inside the latest dated folder.

---

[[Home]] · **Next:** [[Running Backups|Running-Backups]]
