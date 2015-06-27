The Windows ProcMon reporter uses input from Microsoft's Process Monitor. This tool is available for download from https://technet.microsoft.com/en-us/library/bb896645.aspx. Process Monitor is a monitoring tool that shows real-time file system, registry, and process/thread activity.

To collect provenance on Windows using the ProcMon reporter, the following steps must be performed:

1. Start Process Monitor. The tool will automatically begin capturing system-wide events on startup.
2. Perform the tasks for which you want to collect provenance.
3. Stop Process Monitor.
4. Save Process Monitor's log file to disk. This saves information of the recorded system-wide events to a single file.
5. In the SPADE controller, add the ProcMon reporter and provide the path to the saved file as an argument: `-> add reporter ProcMon <path to log file>.`

The ProcMon reporter will process information contained in the log file to generate a provenance graph of the system-wide activity that occurred during capture.