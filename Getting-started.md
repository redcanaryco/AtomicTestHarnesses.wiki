A guide to installing and using AtomicTestHarnesses.

## Contents

- [Contents](#contents)
- [Prepare your environment](#prepare-your-environment)
- [Install AtomicTestHarnesses](#install-atomictestharnesses)
  - [Installing from the PowerShell Gallery](#installing-from-the-powershell-gallery)
  - [Installing as an auto-loaded module](#installing-as-an-auto-loaded-module)
  - [Installing as an explicit import](#installing-as-an-explicit-import)
  - [Fixing common problems](#fixing-common-problems)
- [Explore AtomicTestHarnesses](#explore-atomictestharnesses)
- [Next steps](#next-steps)

## Prepare your environment

Before you install AtomicTestHarnesses, make sure you have the following:

- **PowerShell version 5 or later.** See [Installing PowerShell](https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell?view=powershell-7.1)
  for more information.
- **Permission to test.** Always ask your environment owner for permission
  before executing a test.

## Install AtomicTestHarnesses

There are three ways to install AtomicTestHarnesses: from the [PowerShell Gallery](https://www.powershellgallery.com/),
from GitHub as an [auto-loaded module](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_modules?view=powershell-7#module-auto-loading),
or from GitHub as an explicit import.

### Installing from the PowerShell Gallery

For most users, installing AtomicTestHarnesses from the PowerShell Gallery is
the most straightforward method.

Open PowerShell and run the following command:

```powershell
Install-Module -Name AtomicTestHarnesses -Scope CurrentUser
```

### Installing as an auto-loaded module

To auto-load AtomicTestHarnesses, download the repository from GitHub and place
it in a module directory. There are multiple module directories by default, each
with their own scope and permissions. For example, to make AtomicTestHarnesses
available to all users, copy `AtomicTestHarnesses` to
`%ProgramFiles%\WindowsPowerShell\Modules`.

You can view a list of available directories by executing the following command:

```powershell
(Get-Item Env:\PSModulePath).Value.Split(';')
```

### Installing as an explicit import

To explicity import AtomicTestHarnesses, download the repository from GitHub and
call `Import-Module` on the `AtomicTestHarnesses.psd1` file. For example:

```powershell
Import-Module C:\Users\Test\Desktop\AtomicTestHarnesses\AtomicTestHarnesses.psd1
```

### Fixing common problems

If you download AtomicTestHarnesses from GitHub, your machine might mark the
module as untrustworthy. You can unmark the module by executing the following
command:

```powershell
Get-ChildItem -Path Path\To\AtomicTestHarnesses -Recurse | Unblock-File
```

If you're explicitly importing AtomicTestHarnesses and your machine has Pester
version 3.4.0, you'll need to call `Import-Module` with the
`-SkipPublisherCheck` and `-Force` flags enabled. For example:

```powershell
Import-Module C:\Users\Test\Desktop\AtomicTestHarnesses\AtomicTestHarnesses.psd1 -SkipPublisherCheck -Force
```

## Explore AtomicTestHarnesses

After installing the module, you can view the list of available functions by
running the following command:

```powershell
Get-Command -Module AtomicTestHarnesses
```

To learn more about a particular function, run the following:

```powershell
Get-Help -Name <function name> -Full
```

## Next steps

You can use the functions exposed by `Get-Command` to test your detection
coverage against different attack techniques.

To learn more about using Pester to ensure that your tests run correctly, see
[Validating tests with Pester](https://github.com/redcanaryco/AtomicTestHarnesses/wiki/Validating-tests-with-Pester).
