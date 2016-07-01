**Configuration guide**
***

# Edit configuration file
All WORM-FS parameters are defined in one configuration file located in */etc/WORM.conf*  
You can edit this file with your favorite text editor. For this tutorial, I will use nano.

> sudo nano /etc/WORM.conf

## General parameters
General parameters are defined in section *[Retention]* and are explained below:  

* **ID=1**: Unique ID used to identify this filesystem. It is not used at this day 
* **DefaultRetention=1**: Default retention (in days) used if no filter applies, and no retention is set on parent folder  
* **MountPath=/mnt/WORM**: Target folder where WORM-FS will be mounted. It is the folder you may share to consumers.  
* **RepositoryPath=/tmp**: Source repository where files are physically stored. This folder must not be shared to consumers. It is recommanded to use specific partition as source repository.  
* **Database=10.0.0.1**: This feature is not documented for the moment  


## Log parameters
Log parameters are defined in section *[Logs]* and are explained below:  

* **MaxLogFileLines=1000**: Number of line in one log file. Log file is rotated when this limit is reached. Increasing this value will produce larger log files.
* **MaxAuditFileLines=1000**: Number of line in one audit file. Audit file is rotated when this limit is reached. Increasing this value will produce larger audit files.
* **WriteAuditFiles=0**: If you set 1 to this value, all operations on WORM-FS will be logged in audit files (*/var/log/WORM-Audit**).


## Lock mechanism
You can choose lock mechanism in this section:  

* **AutoLock=0**: If you set 1 to this value, files will be auto locked.
* **LockDelay=3**: Only used if AutoLock is 1. After a new file is closed, or a directory is created, it will not be locked until n seconds. This option allows users to update some file attributes before it is locked. 



## Retention rules
You can create retention rules in section *[Retention]*. They are used only is AutoLock option is equal to 1. Retention rule syntax is:
> Regex=retention in days

For instance, rule below defines retention period of 1 day for files with *.WAV* extension
> \\.WAV$=1

# Create WORM mount folder
You must create folder defined in parameter *MountPath* of *General* section.
According to the default configuration:
> sudo mkdir /mnt/WORM

You can now proceed to [mounting and unmounting process](https://github.com/dfgs/WORM-FS/wiki/Running-guide)
