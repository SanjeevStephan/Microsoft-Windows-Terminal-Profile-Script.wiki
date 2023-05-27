By Default Running PowerShell Script is disabled in Windows & ExecutionsPolicies are undefined or restricted so.., <br/>
Firstly, Check the ExecutionPolicy of the Machine
```
Get-ExecutionPolicy -List
```

Secondly, PowerShell execution policy is required to be one of: Unrestricted, RemoteSigned or ByPass to run the scripts.
```
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned 
```
or simply bypass the warning using below command
```
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy Bypass 
```
Now You can run unsigned scripts from the terminal.

## For Windows 11 
> Installation for the windows 11 can be done from <b>New Microsoft Terminal</b> Itself

1. To Install Git From Terminal via Winget tool 
Install [winget tool](https://docs.microsoft.com/en-us/windows/package-manager/winget) if you don't already have it, <br/> 
then type this command in command prompt or Powershell.
```
winget install --id Git.Git -e --source winget
```
2. Install PowerShell using Winget (recommended) <br/>
The following commands can be used to install PowerShell using the published winget packages:
```
winget search Microsoft.PowerShell
```
3. You'll get Output below like this
```
Name               Id                           Version Source
---------------------------------------------------------------
PowerShell         Microsoft.PowerShell         7.3.4.0 winget
PowerShell Preview Microsoft.PowerShell.Preview 7.4.0.3 winget
```
4. Now Install PowerShell or PowerShell Preview using the id parameter
```
winget install --id Microsoft.Powershell --source winget
```
or 
```
winget install --id Microsoft.Powershell.Preview --source winget
```
Note : You have to execute any one of the command and not both <br/>
You should the success message like this below
```
Found PowerShell [Microsoft.PowerShell] Version 7.3.4.0
This application is licensed to you by its owner.
Microsoft is not responsible for, nor does it grant any licenses to, third-party packages.
Successfully verified installer hash
Starting package install...
Successfully installed
```
5. Verify The Powershell Installation by checking its version using below command
```
$PSVersionTable
```
6. To Know the Location of your <b>Terminal Profile, simply execute the below command
```
$profile
```
Note : For window 11 your profile directory should be the below output | Under <b> \Documents\OneDrive\PowerShell </b>
```
C:\Users\Stephan\OneDrive\Documents\PowerShell\Microsoft.PowerShell_profile.ps1
```
5. If all the things went well you will be greeted by the terminal,similarly like this. [CLick here to see the log](https://github.com/SanjeevStephan/superuser/blob/main/assets/log/welcome_log.txt)

## For Windows 10

1. To Download **git** for terminal [click here](https://git-scm.com/downloads)
2. Now Copy below url and paste it in browser or Alternatively [Click Here to Download PowerShell](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.3#msi)
```
https://aka.ms/PSWindows
```
3. Verify The Powershell Installation by checking its version using below command
```
$PSVersionTable
```
4. To Know the Location of your <b>Terminal Profile, simply execute the below command
```
$profile
```
for window 10 your profile directory should be the below output
```
C:\Users\Stephan\Documents\PowerShell\Microsoft.PowerShell_profile.ps1
```
5. Open Terminal & navigate to User's home directory which is (C:\Users\\<username\>\Documents\)
```
cd $home\Documents
 ```
11. Clone the repository using *git clone*
 ```
 git clone https://github.com/SanjeevStephan/superuser.git
```
12. Now you will see a folder named SuperUser, renamed it to PowerShell
```
mv .\SuperUser PowerShell
```
13. Restart the Terminal & start powerShell
```
 pwsh
```
14. If all the things went well you will be greeted by the terminal,similarly like this. [CLick here to see the log](https://github.com/SanjeevStephan/superuser/blob/main/assets/log/welcome_log.txt)
