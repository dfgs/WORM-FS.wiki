**Running guide**
***

# Mounting WORM-FS
In order to manually mount WORM filesystem you can use the following command:
>sudo /usr/local/bin/WORM -o allow\_other,default\_permissions

It is possible to pass commands to FUSE using parameters *-o param1,param2,...* For useable parameters, please consult FUSE documentation.

When started, you can try to create protected file:
> cd /mnt/WORM  
> ll >test.txt
> getretention test.txt

Console output should show...
> Rention is n day(s)  
> Expiration date is xxxxx  
> Media is not expired  

...according to retention rules defined in *WORM.conf* file.

Now try to delete this protected file:
> sudo rm test.txt

Console output should show something similar to
> rm: cannot remove file test.txt: Read-only file system

# Unmounting WORM-FS
WORM filesystem can be manually unmounted using the following command:
>sudo fusermount -u /mnt/WORM

# Automatic startup
You can automatically mount/unmount WORM filesystem by creating a daemon.  
On CentOS 7 you can follow steps below:

>cd /usr/lib/systemd/system  
>sudo nano WORM.service

Copy paste this lines into your *WORM.service* file.  
>[Unit]  
>Description=WORM service  
>Requires=iscsi.service  
>After=iscsi.service  

>[Service]  
>Type=forking  
>ExecStart=/usr/local/bin/WORM -o allow\_other,default\_permissions  
>ExecStop=fusermount -u /mnt/WORM  

>[Install]  
>WantedBy=multi-user.target  

You can adjust service dependencies according to your own configuration (*Requires* and *After* sections)