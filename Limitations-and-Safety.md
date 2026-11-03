PsMyBackup is intentionally simple: it copies ordinary files into dated folders. This makes backups easy to inspect and restore, but it also means there are situations it cannot fully protect against.

## What PsMyBackup does not do

Not included | What this means for you
------------ | -----------------------
Automatic restore | Use your file manager or normal copy commands to restore files
Incremental or differential backups | Each run makes a new snapshot and may copy the same files again
Compression | Backup files are kept in their ordinary, uncompressed formats
Encryption | Files in snapshots are not encrypted by PsMyBackup; protect destination access yourself
Filesystem snapshots or volume shadow copies | Files edited while being copied may be inconsistent
Special database/application backup support | Databases, virtual machines, and some application data may need their own backup procedures
Complete metadata preservation | ACLs, ownership, Linux permissions, alternate data streams, and some filesystem attributes are not explicitly preserve
Following symbolic links and junctions | Linked entries inside a source are skipped; linked source/target paths are rejected
Automated cloud upload | You must separately arrange any remote/off-site storage
Protection from every local attack or filesystem race | Retention checks reduce risk but cannot make deletion safe against hostile concurrent filesystem changes

## A successful copy is not a complete backup strategy

For important data, consider keeping **several generations** of backups and a **separate protected or off-site copy**. This protects you from more than simple accidental deletion—for example, a failed disk, theft, ransomware, or damage to the backup location.

Don't rely solely on backups stored on the same physical disk as the source.

## Live files and changing data

PsMyBackup can compare sizes, hashes, and modification times while copying, but it cannot guarantee an application-consistent state for a folder containing files that are changing at the same time. Save and close important documents if practical. For active databases and other services, use that application's supported backup method.

## Encryption and privacy

The files inside a snapshot are directly readable by anyone with access to them. If the files contain personal, confidential, or regulated information, protect the backup disk, destination permissions, and any off-site copies. Disk-level encryption or another suitable storage protection mechanism is separate from PsMyBackup.

## Windows sleep prevention

For long-running backups, `Backup-MyFiles -PreventSleep` can request that Windows **not enter automatic idle sleep** until the backup ends. It is optional, applies only to real backups, and is **not supported on Linux**. The execution-state request is released afterward; PsMyBackup does not modify Windows power plans.

This option does not prevent explicit sleep or shutdown, reliably override laptop-lid actions, or disable USB selective suspend or an external drive's own power management. Make sure an external or network destination remains available for the entire backup. See [[Running Backups|Running-Backups]] for usage.

## Automatic deletion deserves special care

Retention deletes old snapshots when you explicitly enable it and its rules select them. PsMyBackup checks for recognized snapshot markers and refuses linked entries, but no automated deletion tool can guarantee safety if another program is maliciously changing paths during the operation.

Always preview retention, keep conservative limits, and retain an additional independent backup for irreplaceable data.

## What should I check regularly?

1. The last scheduled run actually happened.
2. Its result was `SUCCESS`, not `PARTIAL` or `FAILED`.
3. The new snapshot contains the files you expected.
4. You can restore and open a test file.
5. The destination has enough space for future snapshots.
6. If using retention, older backup generations are still available when needed.

These habits are more important than any single configuration option.

---

[[Home]] · [[Restoring Files|Restoring-Files]] · [[Retention]]
