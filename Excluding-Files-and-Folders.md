Sometimes you do not want to back up everything inside a folder. For example, you might want to leave out temporary files, generated output, or a large cache folder.

Use the `Ignore` setting in a source entry:

```powershell
Sources = @(
    @{
        Name = 'Documents'
        Path = 'C:\Users\Alice\Documents'
        Ignore = @(
            '*.tmp'
            '*.bak'
            '~$*'
        )
    }
)
```

This is an excerpt that belongs inside a complete `backup.psd1` file. The patterns affect **only that source**.

## Common patterns

| Pattern | What it excludes |
| --- | --- |
| `'*.tmp'` | Files ending in `.tmp`, at any folder depth |
| `'*.bak'` | Files ending in `.bak`, at any folder depth |
| `'~$*'` | Filenames starting with `~$`, such as temporary Office files |
| `'**/*.log'` | `.log` files inside the source tree |
| `'**/.git/'` | Directories named `.git` anywhere in the source tree |
| `'**/node_modules/'` | Directories named `node_modules` anywhere in the source tree |
| `'/temp/'` | The `temp` directory at the **top level** of that source |
| `'!important.bak'` | Include `important.bak` again if an earlier rule excluded it |

Use `/` inside patterns, even on Windows.

## Understanding wildcards

- `*` means any number of characters **within one folder level**.
- `?` means exactly one character (not `/`).
- `**` can match across folders.
- `**/` means zero or more folder levels.
- A pattern ending with `/` applies to a **directory**, not an individual file.
- A pattern starting with `/` is anchored to the top of the source.

A simple filename pattern such as `*.tmp` is checked at any folder level. A pattern containing `/` normally starts at the source root, unless you use `**/` to match directories at different depths.

## Pattern order matters

PsMyBackup checks rules **from top to bottom**. The last matching rule wins.

Example:

```powershell
Ignore = @(
    '*.bak'
    '!important.bak'
)
```

All `.bak` files are excluded, except files named `important.bak`.

**Important limitation:** If an entire directory is excluded, PsMyBackup does not enter it. A later `!` rule **cannot** bring back a file buried inside that excluded directory. To include a file in such a directory, adjust the directory-exclusion rule instead.

## Do I need to exclude links?

No. PsMyBackup automatically **skips symbolic links and junctions encountered while scanning a source**, instead of following them. It also rejects linked source roots and existing linked path ancestors as a safety measure. This is separate from ignore rules.

## Do ignore patterns work on Linux?

Yes. On Windows, pattern matching ignores letter case; on Linux, pattern matching is case-sensitive according to the module's platform check. For example, `*.tmp` may not match `FILE.TMP` on Linux.

## Test your patterns before copying

```powershell
$result = Backup-MyFiles -ConfigPath './backup.psd1' -Test
$result.FilesPlanned
$result.Ignored
$result.ReportText
```

Look at the total files planned and compare them with your expectations. The `Ignored` counter tracks excluded filesystem entries, not necessarily every file inside an excluded directory. For a large source, verify a small test folder first so you know how your patterns behave.

---

[[Home]] · [[Configuration Reference|Configuration-Reference]] · [[Running Backups|Running-Backups]]
