

## Plone Installation
Here we describe how to install Plone on Ubuntu Linux system. For an installation in a different operating system check the Plone online documentation, [here](http://docs.plone.org/4/en/manage/installing/installation.html). The installation process requires user to have root privileges and a basic knowledge with Linux command lines using a Terminal. If you are not familiar with UNIX operating system read this tutorial [Linux shell tutorial](http://linuxcommand.org/learning_the_shell.php). Please note that a single line must be complete at a time.

## Plone dependencies
Plone framework requires the installation of additional system packages. Without those packages available in your system Plone will not compile.
```Shell
sudo apt-get install build-essential gcc python-dev git-core libffi-dev
sudo apt-get install libpcre3 libpcre3-dev autoconf libtool pkg-config
sudo apt-get install zlib1g-dev libssl-dev libexpat1-dev libxslt1.1 libssl1.0-dev
sudo apt-get install gnuplot libcairo2 libpango1.0-0 libgdk-pixbuf2.0-0
sudo apt-get install libxml2-dev libxslt1-dev
```

* If you cannot install zlib1g-dev package, you can try to run this command:
** ```sudo apt install zlib1g=1:1.2.8.dfsg-2ubuntu4```

* If you cannot install libssl1.0-dev package by default, then you can try to run this command without it:
** ```sudo apt-get install zlib1g-dev libssl-dev libexpat1-dev libxslt1.1```

In Ubuntu 16.04 LTS x64 system, you can re-run these commands above to confirm the installed packages:
> build-essential is already the newest version (12.1ubuntu2).
gcc is already the newest version (4:5.3.1-1ubuntu1).
libffi-dev is already the newest version (3.2.1-4).
git-core is already the newest version (1:2.7.4-0ubuntu1.6).
python-dev is already the newest version (2.7.12-1~16.04).> 
> autoconf is already the newest version (2.69-9).
libpcre3 is already the newest version (2:8.38-3.1).
libpcre3-dev is already the newest version (2:8.38-3.1).
libtool is already the newest version (2.4.6-0.1).
pkg-config is already the newest version (0.29.1-0ubuntu1).> 
