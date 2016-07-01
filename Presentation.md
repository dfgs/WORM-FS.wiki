**Presentation**
***

# What is WORM-FS ?
WORM-FS is WORM (Write Once Read Many) compliant file system. Once a file is created, you cannot delete or update it, until the retention period has expired.

# How it works ?
WORM-FS uses linux FUSE (File System in User Space). It uses existing hardware storage space in order to store files, and act as a gateway to the user.
WORM repository can be exposed to users through any file service such FTP or SAMBA.
WORM-FS can be used locally as well.

![WORM-FS diagram](https://github.com/dfgs/WORM-FS/wiki/WORMFS.png) 
# How is retention managed ?
WORM-FS supports two retention modes explained below.
# Auto lock
You can set up retention periods at file level using filters. For instance, you can choose to set retention period of 1 year for png files, retention period of 6 month for wav files etc... If no filter applies to one file/folder, the parent folder retentions is used. For this reason you can set hierarchical structures, for instance one root folder with 5 years retention, another one with 2 years retention etc...
With auto lock option, files and folders are locked automatically. A lock delay can be defined in [configuration file](https://github.com/dfgs/WORM-FS/wiki/Configuration-guide).  

**Note**: Retention information is stored in file's extended attributes and is defined in days.
# Manual lock
Without the auto lock option, you can control lock mechanism and retention periods per file/folder. By default a new created file will not be locked and will not have any retention period. In order to lock the file you must follow the steps below:

* Set file read-only
* Set file access-time to the expiration date

Please find an example below for file test.txt:
>chmod a-w test.txt  
>touch -a -t 299901010000.00 test.txt

text.txt will be protected until first january 2999.

**Note**: Retention information is stored in file's extended attributes and is defined in days. 