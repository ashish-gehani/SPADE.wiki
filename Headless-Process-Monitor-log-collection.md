## Headless Windows 10 virtual machine Process Monitor log collection

This page describes how to use [Process Monitor](https://docs.microsoft.com/en-us/sysinternals/downloads/procmon) from the command line in a headless [Windows 10](https://www.microsoft.com/en-us/software-download/windows10ISO) [VirtualBox](https://www.virtualbox.org/) virtual machine (VM).

### Setup the VM

* Create and start a Windows VM using VirtualBox.
* Open PowerShell with Administrator privileges and enable `OpenSSH server`. To do so, follow the steps [here](https://docs.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse#install-openssh-using-powershell).
* Download and extract [Process Monitor](https://docs.microsoft.com/en-us/sysinternals/downloads/procmon).
* Download the Process Monitor configuration from [here](https://github.com/ashish-gehani/SPADE/raw/master/cfg/spade.reporter.ProcMon.pmc). Store the file in the same directory as Process Monitor.
* Stop the Windows VirtualBox VM.
* In VirtualBox, update the Windows VM networking settings to enable port forwarding from host `0.0.0.0:2222` to guest `<guest_ip>:22`.
  * `guest_ip` can be found with the Windows command `ipconfig`.
* Start the VirtualBox Windows VM with the `Headless Start’ option.
  * This can be done at the command line with `VBoxManage`.
* On the host machine, use an `ssh` client to connect to the Windows VM:
  * `ssh <windows_user_name>@localhost -p 2222`

### Run Process Monitor from the command line
* In the Windows VM, change the directory to the one where Process Monitor was extracted.
* Start Process Monitor to capture events:<BR>
 `.\Procmon64.exe /BackingFile .\audit.pml /NoFilter /AcceptEula /LoadConfig .\spade.reporter.ProcMon.pmc /Quiet`
  * `/BackingFile`: Only PML format is supported for the log to be saved. It will be converted to XML later.
  * `/NoFilter`: Do not use any saved/default filters.
  * `/AcceptEula`: Prevent a pop-up from appearing if Process Monitor has never been used before.
  * `/LoadConfig`: Path to the configuration file that specifies the columns required by SPADE.
  * `/Quiet`: Suppress the filter confirmation pop-up.
* Perform the activity that is to be recorded.
* Stop Process Monitor: `.\Procmon64.exe /Terminate`.
  * If Process Monitor is otherwise terminated (via the `taskkill` command, for example), the Process Monitor output `audit.pml` file may be corrupted.
  * To ensure that Process Monitor has stopped, the PowerShell command `Get-Process Procmon64` can be used.

### Convert PML to XML

* The output file ‘audit.pml’ can be converted to ‘XML’ using the command:
  * `.\Procmon64.exe /OpenLog .\audit.pml /LoadConfig .\spade.reporter.ProcMon.pmc /SaveAs .\audit.xml`
  * This instance of Process Monitor does not need to be terminated explicitly. It will end when the conversion completes.