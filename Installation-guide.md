**Installation guide**
***

# Prerequisites
In order to install WORM-FS you need the following prerequisistes:  

* gcc compiler installed on your system  
* FUSE headers files
* [libini library](https://github.com/dfgs/libini.git)
* [liblog library](https://github.com/dfgs/liblog.git)

On centos you can install this prerequisites using the following commands:  
>sudo yum install gcc  
>sudo yum install fuse-devel

You can download/compile/install libini and liblog with the same procedure as below

# Download source code
You can download [zip file](https://github.com/dfgs/WORM-FS/archive/master.zip) from git hub, or clone local repository on your computer using command above:
> cd ~  
> git clone https://github.com/dfgs/WORM-FS.git  

Once the source files are downloaded, you can proceed to the compilation steps...

# Compilation
From command line, navigate to the source file location:

> cd ~/WORM-FS

Compile and install core program:

> aclocal  
> autoconf  
> automake --add-missing  
> ./configure  
> make  
> sudo make install

Optional: compile and install utilities:

> cd utils  
> make  
> make install

If everything compiled fine, you can proceed to [configuration steps](https://github.com/dfgs/WORM-FS/wiki/Configuration-guide)