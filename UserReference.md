# Basic information
The script 'New-ConfiguredVM.ps1' creates a new virtual machine to be used in Microsoft Hyper-V and configures most settings so that the OS can be installed.
The VM will be equiped with a virtual DVD, in which an ISO-Image is loaded.

**The script needs to be executed with administrative privileges!**

The lines xx to yy of the file 'New-ConfiguredVM.ps1' are used to configure the VM that is created afterwards. The following table lists all the params and explains their use:

> :warning: **WARNING** :warning:
>
> Too little memory will lead to:
> - a 10-minute delay when the VM reboots the first time during installation of the Windows 10
> - a 'WDF VIOLATION' bluescreen, followed by an automatic reboot of the host after the first reboot during installation of Windows 10

 Variable name   | Description   | valid values  | formatation example
-----------------|---------------|---------------| ------
$VMName | The name of the VM | String | "VMName"
$VMGeneration | The generation of the VM (if you don't know which you should use, go with Gen2, it's the newer one)| Integer [1, 2] | 1
$VMMemoryStartupBytes | amount of RAM the VM will allocate on startup in MB| Integer | 2048MB
$MemoryMinimumBytes | minimum amount of RAM the VM will allocate in MB | Integer | 512MB
$MemoryMaximumBytes | maximum amount of RAM the VM will allocate | Integer | 4096MB
$DynamicMemory | boolean that decides whether the VM should allocate memory dynamically or not | Boolean | $true
$SecureBoot | boolean that decides whether the VM should use Secure Boot or not | Boolean | $true
$ProcessorCount | the number of processor cores that are designed to the VM | Integer | 2
$VMVHDSize | capacity of virtual disk in GB | Integer | 32GB
$VMHasDvdDrive | boolean that decides whether the VM should be equiped with a DVD drive | Boolean | $true
$IsoImage | Path to the iso-file that should be put in the DVD Drive | String | "c:\path\to\file.iso"
$VMDescription | VM description (displayed in Hyper-V-Manager) | String | "Description"
$StartAction | Automatic Start Action | *Nothing* or *StartIfRunning* or *Start* | "Nothing"
$StopAction | Automatic Stop Action | *TurnOff* or *Save* or *ShutDown* | "TurnOff"
