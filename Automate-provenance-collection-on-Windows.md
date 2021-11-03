## ProcessMonitor usage in a Headless Window 10 VM ##

This page describes how to use [ProcessMonitor](https://docs.microsoft.com/en-us/sysinternals/downloads/procmon) from CLI on a headless [Windows 10](https://www.microsoft.com/en-us/software-download/windows10ISO) [VirtualBox](https://www.virtualbox.org/) VM.

* Create and normally start a Windows 10 VM using VirtualBox
* Open PowerShell with Administrator privileges, and enable `OpenSSH server` by following the steps [here](https://docs.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse#install-openssh-using-powershell)
* Download [ProcessMonitor](https://docs.microsoft.com/en-us/sysinternals/downloads/procmon), and extract it in a convenient location
* Download ProcessMonitor configuration file from [here](https://github.com/ashish-gehani/SPADE/raw/master/cfg/spade.reporter.ProcMon.pmc), and store it in the same location as ProcessMonitor
* Stop Windows 10 VirtualBox VM
* In VirtualBox, update Widnows 10 VM networking settings to enable port forwarding from host `0.0.0.0:2222` to guest `<guest_ip>:22`
  * Guest IP can be found using the Windows 10 command `ipconfig`
* Start Windows 10 VM by selecting the ‘Headless Start’ option (this can be done from command line in the host, too)
* On host machine, use SSH client to connect to Windows VM: ‘ssh <windows_user_name>@localhost -p 2222’
* Navigate to the location where ProcessMonitor was extracted
* Start ProcessMonitor to capture events: `.\Procmon64.exe /BackingFile .\audit.pml /NoFilter /AcceptEula /LoadConfig .\spade.reporter.ProcMon.pmc /Quiet`
  * `/BackingFile`: Only PML format is supported for the log to be saved – It will be converted to XML later.
  * `/NoFilter`: Do not use any saved/default filters
  * `/AcceptEula`: Prevent a pop-up to appear if ProcessMonitor is never used before
  * `/LoadConfig`: Path to the configuration file that specifies the columns required by SPADE
  * `/Quiet`: Prevent filter confirmation pop-up
* Perform Windows 10 activity
* Stop ProcessMonitor: `.\Procmon64.exe /Terminate`. If ProcessMonitor is terminated some other way (like `taskkill` command) then the ProcessMonitor output `audit.pml` file will become corrupted
  * To ensure, that ProcessMonitor has indeed stopped, the PowerShell command `Get-Process Procmon64` can be used to confirm it
* The output file ‘audit.pml’ can to be converted to ‘XML’ using the command: `.\Procmon64.exe /OpenLog .\audit.pml /LoadConfig .\spade.reporter.ProcMon.pmc /SaveAs .\audit.xml`
  * This instance of ProcessMonitor does not need to be terminated because it ends on its own once the conversion is done
