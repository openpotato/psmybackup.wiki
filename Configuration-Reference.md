PsMyBackup reads its settings from a plain-text file named **`backup.psd1`**. You can edit it with Notepad, nano, or any other text editor. This page explains **all supported settings**. You do not need to use every setting; omitted optional settings use the defaults shown below.

If you are new to PsMyBackup, complete [[Quick Start|Quick-Start]] first. Return here when you want to change how backups behave.

## How to edit a `.psd1` file

A PsMyBackup configuration contains an `@{ ... }` block. Each setting has a name, an equals sign, and a value:

```powershell
@{
    Version = '1.0.0'
    TargetFolder = 'D:\Backups'
    Sources = @(
        @{ Name = 'Documents'; Path = 'C:\Users\Alice\Documents' }
    )
}
```

Basic rules:

- Put paths and words inside straight single quotes, such as `'Documents'` or `'Sha256'`.
- Use `$true` and `$false` for yes/no settings, **without quotes**.
- Use ordinary numbers for counts and delays, **without quotes**.
- Use `$null` where documented to switch off a limit.
- A line beginning with `#` is a comment. PsMyBackup ignores it.
- Keep the opening and closing brackets balanced: `@{ ... }` for a group of settings; `@( ... )` for a list.
- Setting names and value choices are validated. An unknown setting causes an error rather than being silently ignored.

## A complete, annotated example

You can use this as a starting point, but **change the paths** before running it:

```powershell
@{
    Version = '1.0.0'
    TargetFolder = 'D:\Backups'
    LogCopiedFiles = $false

    Policies = @{
        MissingSource = 'fail'
        ItemError = 'skip'
        ExistingSnapshot = 'suffix'
        ExistingFile = 'fail'
        RetryCount = 0
        RetryDelayMilliseconds = 250
    }

    Verification = @{
        Mode = 'Size'
    }

    Preflight = @{
        CheckDiskSpace = $false
        MinimumFreeBytes = 0
        CheckTargetWrite = $false
    }

    Retention = @{
        Enabled = $false
        KeepLast = 10
        MaxAgeDays = 30
        IncludeNonSuccessful = $false
    }

    Manifest = @{
        Enabled = $false
        IncludeHashes = $false
    }

    Metadata = @{
        PreserveTimestamps = $true
        PreserveAttributes = $false
    }

    Sources = @(
        @{
            Name = 'Documents'
            Path = 'C:\Users\Alice\Documents'
            Ignore = @('*.tmp', '~$*', '**/.git/')
        }
        @{
            Name = 'Pictures'
            Path = 'C:\Users\Alice\Pictures'
            Verification = @{ Mode = 'Sha256' }
        }
    )
}
```

**Important:** This is a Windows example. See [[Example Configurations|Example-Configurations]] for Linux paths.

## General settings

Setting | Required? | Default | Meaning
------- | --------- | ------- | -------
`Version` | Yes | No default | Must be the string `'1.0.0'`
`TargetFolder` | Yes | No default | Parent folder in which the dated backup folders are created
`Sources` | Yes | No default | One or more source folders to back up
`LogCopiedFiles` | No | `$false` | Include an event for every copied file in the report; reports can become large

**Paths:** Relative paths in `Sources[].Path` and `TargetFolder` are resolved relative to the folder containing `backup.psd1`, not necessarily the folder from which you run PowerShell. Environment-variable placeholders such as `%USERNAME%` are expanded when supported by your environment. For beginners, absolute paths are clearest.

A source must not overlap the backup destination: for example, do not back up `C:\` into `C:\Backups`. Existing symbolic links or junctions in source and destination paths (including parent folders) are rejected.

## Sources: the folders to copy

Every entry in `Sources = @(...)` is a group of settings for one source folder.

Setting | Required? | Meaning
------- | --------- | -------
`Path` | Yes | Existing folder to copy (or a missing folder handled by `MissingSource`)
`Name` | No | Folder name used *inside* every snapshot; if omitted, the final part of `Path` is used
`Ignore` | No | Patterns for excluding files and directories
`Policies` | No | Overrides selected global policies for this source
`Verification` | No | Overrides the global file-verification mode
`Metadata` | No | Overrides the global metadata settings

Example of two sources:

```powershell
Sources = @(
    @{ Name = 'Documents'; Path = 'C:\Users\Alice\Documents' }
    @{ Name = 'Pictures';  Path = 'C:\Users\Alice\Pictures' }
)
```

The names must be unique and valid folder names. You cannot use a name such as `My/Files` or a reserved Windows device name like `CON`.

## Policies: what to do when something goes wrong

Put these under the top-level `Policies = @{ ... }` group. Most of them can also be set for an individual source.

Setting | Default | Allowed values | Meaning
------- | ------- | -------------- | -------
`MissingSource` | `'fail'` | `'fail'`, `'skip'` | Stop if a source folder is missing, or record an error and continue
`ItemError` | `'skip'` | `'fail'`, `'skip'` | Stop on an individual file/folder error, or record it and continue
`ExistingSnapshot` | `'suffix'` | `'fail'`, `'suffix'` | If a dated folder name already exists, stop or add `_0001`, `_0002`, etc.
`ExistingFile` | `'fail'` | `'fail'`, `'skip'`, `'overwrite'` | What to do if a destination file already exists
`RetryCount` | `0` | Whole number `0`–`20` | Number of **additional** copy attempts after the first
`RetryDelayMilliseconds` | `250` | Whole number `0`–`60000` | Delay between attempts, in milliseconds

`ExistingSnapshot` is **global only**; you cannot override it for one source.

**Recommended for most users:** Keep `MissingSource = 'fail'`, `ExistingFile = 'fail'`, and `ExistingSnapshot = 'suffix'`. These are conservative settings. `ItemError = 'skip'` allows the backup to finish with a `PARTIAL` result if a particular file could not be copied. If you prefer the entire run to fail immediately on such a problem, use `ItemError = 'fail'`.

For example, to retry a file twice and stop if that source has a file error:

```powershell
@{
    Name = 'ImportantFiles'
    Path = 'C:\ImportantFiles'
    Policies = @{
        RetryCount = 2
        ItemError = 'fail'
    }
}
```

## Verification: check copied files

```powershell
Verification = @{ Mode = 'Size' }
```

| `Mode` | Meaning | Relative effort |
| --- | --- | --- |
| `'None'` | Do not perform the extra size or hash verification step | Lowest |
| `'Size'` | Check that source and copy have matching sizes | Low; **default** |
| `'Sha256'` | Read and compare SHA-256 hashes of source and copy | Higher; reads file contents again |

`Sha256` provides stronger detection of accidental copy errors but is slower, especially for large files. See [[Verifying Backups and Reading Reports|Verification-and-Reports]].

Individual sources can override the global mode:

```powershell
Verification = @{ Mode = 'Size' }

Sources = @(
    @{
        Name = 'Important'
        Path = 'C:\Important'
        Verification = @{ Mode = 'Sha256' }
    }
)
```

## Preflight: optional checks before copying

```powershell
Preflight = @{
    CheckDiskSpace = $false
    MinimumFreeBytes = 0
    CheckTargetWrite = $false
}
```

Setting | Default | Meaning
------- | ------- | -------
`CheckDiskSpace` | `$false` | Estimate how much data will be copied and compare it with available destination space
`MinimumFreeBytes` | `0` | Extra free space, in **bytes**, to leave available when checking disk space
`CheckTargetWrite` | `$false` | Temporarily create and delete a small test file in the destination

The disk-space estimate requires an extra source scan during normal backups. It is not a guarantee: files can change, and other programs can use storage space afterward. `CheckTargetWrite` never runs during `-Test` or `-WhatIf`.

## Retention: delete old snapshots automatically

**Off by default.** Enable only after you understand the rules:

```powershell
Retention = @{
    Enabled = $false
    KeepLast = 10
    MaxAgeDays = 30
    IncludeNonSuccessful = $false
}
```

Setting | Default | Meaning
------- | ------- | -------
`Enabled` | `$false` | Enable or disable automatic deletion
`KeepLast` | `10` | Protect at least this many newest eligible snapshots
`MaxAgeDays` | `30` | Protect snapshots younger than this many days
`IncludeNonSuccessful` | `$false` | Whether completed-with-errors and failed snapshots may also be considered for deletion

With both `KeepLast` and `MaxAgeDays`, **both conditions must be met before deletion**: a snapshot must be outside the newest `KeepLast` *and* be older than `MaxAgeDays`. Either limit can be set to `$null` to disable that one rule. You cannot enable retention with both limits set to `$null`.

Deletion is attempted **only after a successful real backup**. A preview shows candidates but deletes nothing. See [[Keeping and Deleting Old Backups|Retention]] before switching this on.

## Manifest: optional file list

```powershell
Manifest = @{
    Enabled = $false
    IncludeHashes = $false
}
```

Setting | Default | Meaning
--- | --- | ---
`Enabled` | `$false` | Save `backup-manifest.json`, a machine-readable list of copied files
`IncludeHashes` | `$false` | Add SHA-256 hashes to manifest entries

`IncludeHashes = $true` requires `Enabled = $true`. Hashing may require extra reads of files, even if verification is set to `'Size'`.

## Metadata: file dates and attributes

```powershell
Metadata = @{
    PreserveTimestamps = $true
    PreserveAttributes = $false
}
```

Setting | Default | Meaning
--- | --- | ---
`PreserveTimestamps` | `$true` | Preserve supported file and directory modification dates
`PreserveAttributes` | `$false` | Preserve supported filesystem attributes, such as read-only where supported

**These settings do not promise to preserve file ownership, access-control lists (ACLs), Linux permissions, or other security metadata.** The exact attributes available vary between filesystems.

## Global defaults and per-source changes

Most policies, verification settings, and metadata settings are applied in this order:

1. PsMyBackup's built-in default.
2. The setting in the main configuration.
3. The setting written for that particular source.

Only settings explicitly listed for a source replace the global values. You do not need to repeat everything. `Preflight`, `Retention`, and `Manifest` are global configuration sections.

## After editing: preview again

Every time you change important settings, especially `TargetFolder`, `Sources`, or `Retention`, run:

```powershell
Backup-MyFiles -ConfigPath './backup.psd1' -Test
```

Make sure the listed source and destination paths are exactly what you intended.

---

[[Home]] · [[Quick Start|Quick-Start]] · [[Excluding Files and Folders|Excluding-Files-and-Folders]] · [[Retention]]
