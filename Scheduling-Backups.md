You can run PsMyBackup whenever you want from PowerShell, or ask your computer to run it regularly. Common choices are once per day or once per week.

> [!TIP]
> **Before scheduling:** Make sure one manual backup has finished with `SUCCESS` and that you have successfully restored a test file. Also make sure the backup destination is available at the scheduled time.

## Step 1: Create a small run file

This is an optional one-time setup. The file tells the scheduler how to run the backup and how to report problems.

Create a plain-text file named **`run-backup.ps1`** in the **same folder** as `backup.psd1`:

```powershell
$ErrorActionPreference = 'Stop'

Import-Module PsMyBackup -ErrorAction Stop

$configPath = Join-Path $PSScriptRoot 'backup.psd1'
$result = Backup-MyFiles -ConfigPath $configPath -ErrorAction Stop

Write-Output "PsMyBackup status: $($result.Status)"
Write-Output "Snapshot: $($result.SnapshotPath)"

if ($result.Status -ne 'SUCCESS') {
    throw "Backup needs attention. Status: $($result.Status)"
}
```

You do **not** need to understand this script in order to use it; you only need to save it with exactly that file name. It uses the `backup.psd1` file next to it. The script considers both `PARTIAL` and `FAILED` backups unsuccessful, so a scheduler can flag them.

Try running it manually in PowerShell 7:

```powershell
./run-backup.ps1
```

You should see a success message and the new snapshot path. If not, fix the configuration or permissions before continuing.

### Optional: prevent idle sleep during a Windows scheduled backup

On **Windows only**, you can replace the `Backup-MyFiles` line in `run-backup.ps1` with:

```powershell
$result = Backup-MyFiles -ConfigPath $configPath -PreventSleep -ErrorAction Stop
```

This keeps Windows from entering automatic idle sleep while the real backup runs. The request is released when the backup ends, including on failure; no power-plan settings are changed. **Leave the original line unchanged on Linux**, where `-PreventSleep` is not supported. For limitations, see [[Running Backups|Running-Backups]].

## Windows: Task Scheduler

Windows includes **Task Scheduler**, which can start PowerShell automatically.

1. Open the Start menu, search for **Task Scheduler**, and open it.
2. Choose **Create Basic Task**.
3. Give it a name such as `PsMyBackup daily backup`.
4. Choose **Daily** (or another preferred schedule).
5. For the action, choose **Start a program**.
6. In **Program/script**, enter the path to PowerShell 7, commonly:

   ```text
   C:\Program Files\PowerShell\7\pwsh.exe
   ```

7. In **Add arguments**, enter (change the path as needed):

   ```text
   -NoProfile -NonInteractive -File "C:\BackupConfig\run-backup.ps1"
   ```

8. Finish the wizard, then right-click the new task and choose **Run** to test it.
9. Check **Last Run Result**, the latest dated backup folder, and `backup-report.txt`.

The scheduled task must run under an account that can read every source folder and write to the destination. If your destination is a removable or network drive, its drive letter and accessibility may be different for scheduled tasks. Prefer a stable, verified destination path.

> [!TIP]
> Some Task Scheduler options, such as running while you are logged out, may require the account password or additional Windows configuration. Verify these settings with a test run; do not assume the task can access files or mapped network drives just because manual runs succeed.

## Linux: cron

On Linux, you can use `cron` if your computer has it installed and running.

Find the PowerShell executable:

``` bash
command -v pwsh
```

This often prints `/usr/bin/pwsh`. Use the actual path shown on your system.

Open your personal schedule in a terminal:

``` bash
crontab -e
```

Add this line, replacing the username and paths:

``` cron
0 2 * * * /usr/bin/pwsh -NoProfile -NonInteractive -File /home/matthias/backup-config/run-backup.ps1 >> /home/matthias/backup-config/schedule.log 2>&1
```

This requests a backup **every day at 02:00**, using the computer's local time. The output is appended to `schedule.log` so you can inspect errors later. Your Linux account must be able to access the source and destination paths, and the external disk must be mounted before the run.

You can list your cron entries with:

``` bash
crontab -l
```

## Keep an eye on your backups

A schedule alone does not prove that backups are working. Check periodically that:

- New dated snapshots appear at the expected times.
- The latest report says `SUCCESS`.
- The backup disk has enough free space.
- You can restore a recent file.
- If retention is enabled, it is keeping the snapshots you expect.

If a scheduled run reports a problem, see [[Troubleshooting]].

---

[[Home]] · [[Running Backups|Running-Backups]] · [[Troubleshooting]]
