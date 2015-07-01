This page will help you with the configuration process
***

# Edit configuration file
All WORM-FS parameters are defined in one configuration file located in /etc/WORM.conf

You can edit this file with your favorite text editor. For this tutorial, I will use nano.

> sudo nano /etc/WORM.conf

General parameters are explained below:
* ID=1: Unique ID used to identify this filesystem. It is not used at this day 
* DefaultRetention=1: Default retention (in days) used if no filter applies, and no retention is set on parent folder
* MountPath=/mnt/WORM: Target folder where WORM-FS will be mounted. It is the folder you may share to consumers.
* RepositoryPath=/tmp: Source repository where files are physically stored. This folder must not be shared to consumers. It is recommanded to use specific partition as source repository. 
* Database=10.0.0.1: This feature is not used for the moment
* WriteAuditFiles=0: If you set 1 to this value, all operations on WORM-FS will be logged in audit files (/var/log/WORM-Audit*). It is your responsability to manage audit files rotation. 

You can create retention rules in section [Retention]. Retention rule syntax is:
> Regex=retention in days





