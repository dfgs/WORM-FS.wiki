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
You can set up retention periods at file level using filters. For instance, you can choose to set retention period of 1 year for png files, retention period of 6 month for wav files etc... If no filter applies to one file/folder, the parent folder retentions is used. For this reason you can set hierarchical structures, for instance one root folder with 5 years retention, another one with 2 years retention etc...
Retention information is stored in file's extended attributes and is defined in days.