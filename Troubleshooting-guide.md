**Troubleshooting guide**
***
# Troubleshooting
Because WORM-FS is still in early state, and because I cannot test this software on all plateforms, some issues may occurs.
# Parse log files
Logs files are located in */var/log/* Current log file is named *WORM.log* and older files are timestamped as *WORM-xxxxxxx.log*
> cd /var/log  
> ll WORM*.log

You can edit/parse this log files using your favorite text editor:
> tail WORM.log

# Submit a bug
If you are experiencing an issue, I will appreciate if you could submit a bug providing log files, and describing me how to reproduce this issue.
