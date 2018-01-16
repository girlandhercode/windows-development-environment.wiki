### Extra details/info for changes

From: https://superuser.com/a/1272559/252787

   1. Activate Windows Subsystem for Linux either via the "Windows Features" GUI, or, with PowerShell (as administrator): `Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux`.

   2. In any PowerShell-window (admin rights not needed), run `Invoke-WebRequest -Uri https://aka.ms/wsl-ubuntu-1604 -OutFile ~/Ubuntu.zip -UseBasicParsing`.
       - If you do not need the progress-bar, add `$ProgressPreference = 'SilentlyContinue';` in the front of the command.
       - Note that `~/Ubuntu.zip` can be changed to whatever you want.
       - Also note that you can choose your distro. Simply use one of these URLs:
           - Ubuntu: https://aka.ms/wsl-ubuntu-1604
           - openSUSE: https://aka.ms/wsl-opensuse-42
           - SLES: https://aka.ms/wsl-sles-12
   3. Unzip your `Ubuntu.zip` in PowerShell via `Expand-Archive ~/Ubuntu.zip ~/Ubuntu` (or via the Explorer's GUI).
       - Note that `~/Ubuntu` can be changed to whatever you want; this will be the path of its installation.
   4. Now, run `Ubuntu.exe`. It will install Ubuntu right into its path.
   5. Set your username and password.
       - If you're new to Linux: it's best to update all software at the first start by running `sudo apt-get update && sudo apt-get dist-upgrade`.
   6. Whenever needed, run `Ubuntu.exe` to run WSL.
       - My installation didn't put WSL into the Start Menu, so I fear you will have to do that yourself. E.g. simply put a hard link of `Ubuntu.exe into `C:\ProgramData\Microsoft\Windows\Start Menu\Programs`.

