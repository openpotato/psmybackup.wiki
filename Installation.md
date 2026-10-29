PsMyBackup runs inside **PowerShell 7.5 or later**, a modern, cross-platform command-line environment available for Windows and Linux. The commands below must be executed in a PowerShell terminal.

## Step 1: Open PowerShell 7.5 or later

- **Windows:** Open the Start menu, search for **PowerShell 7** or `pwsh`, and launch it. *Windows PowerShell 5.1* is a different, older application and is not supported.
- **Linux:** Open your terminal and enter `pwsh`.

You should see a prompt beginning with `PS`.

Check your PowerShell version:

``` powershell
$PSVersionTable.PSVersion
```

The version must be **7.5 or later**.

If `pwsh` is unavailable or your installed version is too old, install or update PowerShell using the [official installation instructions](https://learn.microsoft.com/powershell/scripting/install/installing-powershell).

## Step 2: Install PsMyBackup

Enter:

```powershell
Install-Module -Name PsMyBackup -Scope CurrentUser
```

`CurrentUser` installs the module just for your account; administrator access is normally unnecessary. If you are asked to trust the PowerShell Gallery, read the prompt and decide whether to continue.

## Step 3: Check the installation

Enter:

```powershell
Get-Command Backup-MyFiles
```

You should see the `Backup-MyFiles` command listed. If you do not, try:

```powershell
Import-Module PsMyBackup
Get-Command Backup-MyFiles
```

## Updating PsMyBackup later

Enter:

```powershell
Update-Module -Name PsMyBackup
```

If you have several versions installed, you can check them with:

```powershell
Get-InstalledModule -Name PsMyBackup -AllVersions
```

## Using a downloaded source copy instead

If you have downloaded or cloned the source repository, open PowerShell in the repository folder and run:

```powershell
Import-Module ./src/PsMyBackup/PsMyBackup.psd1
```

This loads the local version without installing it from the Gallery. You must import it again in a new PowerShell session, unless you install the module separately.

## Where to go next

Continue with **[[Quick Start|Quick-Start]]** to create your first `backup.psd1` file.

---

[[Home]] · **Next:** [[Quick Start|Quick-Start]]
