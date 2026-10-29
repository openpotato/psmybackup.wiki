A few terms used in the wiki, explained without technical background.

Term | Meaning
---- | -------
**Backup** | An extra copy of your files in case the originals are lost or damaged
**Source** | A folder you want to copy into the backup
**Destination / target** | The folder or drive where the backups are stored
**Snapshot** | One dated backup folder created by a single run of PsMyBackup
**Restore** | Copying a file back from a snapshot to where you need it
**Terminal** | An application where you type commands
**PowerShell 7** | The terminal program and command environment used by PsMyBackup
**Module** | The installed package that makes the `Backup-MyFiles` command available
**Configuration file** | The editable `backup.psd1` text file listing your backup settings
**Dry run / preview** | Checking what would happen without making filesystem changes
**Ignore pattern** | A rule that tells PsMyBackup which files or folders to leave out
**Verification** | A check performed to help detect problems in copied files
**SHA-256 hash** | A fingerprint calculated from a file's contents; useful for comparing copies
**Retention** | Rules for deleting selected older backups to free up space
**Manifest** | An optional text file listing the files copied into a snapshot
**Report** | The readable `backup-report.txt` summary of what happened
**Symbolic link / junction** | A special filesystem entry that points to another location; PsMyBackup does not follow these during source traversal
**Lock** | A safeguard to prevent two PsMyBackup runs from writing to the same destination at once
**`SUCCESS`** | The backup completed without reported errors
**`PARTIAL`** | The backup finished but reported non-fatal errors or skipped problem items
**`FAILED`** | A serious error stopped the backup

---

[[Home]] · [[Quick Start|Quick-Start]]
