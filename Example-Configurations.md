These examples can be copied into a plain-text file named `backup.psd1`. **Replace sample user names, folder paths, and drive letters** with paths that exist on your computer.

If you have never used PsMyBackup, follow [[Quick Start|Quick-Start]] before trying the more advanced examples here.

## Windows: Documents to an external disk

```powershell
@{
    Version = '1.0.0'
    TargetFolder = 'E:\MyBackups'

    Sources = @(
        @{
            Name = 'Documents'
            Path = 'C:\Users\Alice\Documents'
        }
    )
}
```

`E:\MyBackups` is just an example. Check which drive letter your external disk currently uses. Don't disconnect the drive while a backup is running.

## Windows: several folders, excluding temporary files

```powershell
@{
    Version = '1.0.0'
    TargetFolder = 'D:\Backups'

    Verification = @{ Mode = 'Size' }

    Sources = @(
        @{
            Name = 'Documents'
            Path = 'C:\Users\Alice\Documents'
            Ignore = @('*.tmp', '~$*', '*.bak')
        }
        @{
            Name = 'Pictures'
            Path = 'C:\Users\Alice\Pictures'
        }
    )
}
```

Each snapshot will have separate `Documents` and `Pictures` folders.

## Linux: files in your home folder

```powershell
@{
    Version = '1.0.0'
    TargetFolder = '/mnt/backup-drive/mybackups'

    Sources = @(
        @{
            Name = 'Documents'
            Path = '/home/alex/Documents'
            Ignore = @('*.tmp', '**/.cache/')
        }
        @{
            Name = 'Pictures'
            Path = '/home/alex/Pictures'
        }
    )
}
```

Make sure the backup disk is **mounted** and writable by your user. Do not accidentally point `TargetFolder` at a new empty folder on your main disk when you expected an external volume. Also note that a symbolic-link mount path may be rejected by PsMyBackup's path-safety checks.

## More careful backup: SHA-256 and no automatic deletion

```powershell
@{
    Version = '1.0.0'
    TargetFolder = 'E:\MyBackups'

    Policies = @{
        MissingSource = 'fail'
        ItemError = 'fail'
        RetryCount = 2
        RetryDelayMilliseconds = 1000
    }

    Verification = @{ Mode = 'Sha256' }

    Retention = @{ Enabled = $false }

    Sources = @(
        @{
            Name = 'ImportantDocuments'
            Path = 'C:\Users\Alice\Documents'
        }
    )
}
```

This example stops when a file cannot be copied even after the configured retries. Verification reads both source and copy to compare content hashes, which can take longer.

## Example with a cautious retention policy

Use this only after making several backups, inspecting them, and understanding the consequences:

```powershell
Retention = @{
    Enabled = $true
    KeepLast = 10
    MaxAgeDays = 30
    IncludeNonSuccessful = $false
}
```

This is a **section** that goes inside a complete `@{ ... }` configuration; it is not a stand-alone configuration file. It means: keep the 10 newest eligible snapshots, and delete older eligible ones only when they are also more than 30 days old. Read [[Retention]] first.

## Preview any example

Enter:

```powershell
Backup-MyFiles -ConfigPath './backup.psd1' -Test
```

---

[[Home]] · [[Configuration Reference|Configuration-Reference]] · [[Quick Start|Quick-Start]]
