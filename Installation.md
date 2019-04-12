

### Plone Installation
Here we describe how to install Plone on Ubuntu Linux system. For an installation in a different operating system check the Plone online documentation, [here](http://docs.plone.org/4/en/manage/installing/installation.html). The installation process requires user to have root privileges and a basic knowledge with Linux command lines using a Terminal. If you are not familiar with UNIX operating system read this tutorial [Linux shell tutorial](http://linuxcommand.org/learning_the_shell.php). Please note that a single line must be complete at a time.

### Plone dependencies
Plone framework requires the installation of additional system packages. Without those packages available in your system Plone will not compile.
```prolog
sudo apt-get install build-essential gcc python-dev git-core libffi-dev
sudo apt-get install libpcre3 libpcre3-dev autoconf libtool pkg-config
sudo apt-get install zlib1g-dev libssl-dev libexpat1-dev libxslt1.1 libssl1.0-dev
sudo apt-get install gnuplot libcairo2 libpango1.0-0 libgdk-pixbuf2.0-0
sudo apt-get install libxml2-dev libxslt1-dev
```
**Note:**
* If you cannot install zlib1g-dev package, you can try to run this command:\
`sudo apt-get install zlib1g=1:1.2.8.dfsg-2ubuntu4`

* If you cannot install libssl1.0-dev package by default, then you can try to run this command without it:\
`sudo apt-get install zlib1g-dev libssl-dev libexpat1-dev libxslt1.1`

In Ubuntu 16.04 LTS x64 system, you can re-run these commands above to confirm the installed packages:
> build-essential is already the newest version (12.1ubuntu2).\
> gcc is already the newest version (4:5.3.1-1ubuntu1).\
> libffi-dev is already the newest version (3.2.1-4).\
> git-core is already the newest version (1:2.7.4-0ubuntu1.6).\
> python-dev is already the newest version (2.7.12-1~16.04).
> 
> autoconf is already the newest version (2.69-9).\
> libpcre3 is already the newest version (2:8.38-3.1).\
> libpcre3-dev is already the newest version (2:8.38-3.1).\
> libtool is already the newest version (2.4.6-0.1).\
> pkg-config is already the newest version (0.29.1-0ubuntu1).
>
> libexpat1-dev is already the newest version (2.1.0-7ubuntu0.16.04.3).\
> libssl-dev is already the newest version (1.0.2g-1ubuntu4.15).\
> libxslt1.1 is already the newest version (1.1.28-2.1ubuntu0.1).\
> zlib1g-dev is already the newest version (1:1.2.8.dfsg-2ubuntu4.1).
> 
> libcairo2 is already the newest version (1.14.6-1).\
> libpango1.0-0 is already the newest version (1.38.1-1).\
> gnuplot is already the newest version (4.6.6-3).\
> libgdk-pixbuf2.0-0 is already the newest version (2.32.2-1ubuntu1.6).
>
> libxml2-dev is already the newest version (2.9.3+dfsg1-1ubuntu0.6).\
> libxslt1-dev is already the newest version (1.1.28-2.1ubuntu0.1).

### Download Plone 4.3 Unified Installer
The product Baobab LIMS is implemented and tested with Plone 4.3.11, a version released in 2016-09-12. You can download Plone 4.3.x by visiting the [Plone site](https://plone.org/download). Select and click on the Unified installer of your choice or use `wget` command line in your terminal with the path to the Plone version to install. Only Plone 4.3.11 can be used. Version 5 is available but will not work.
```
wget --no-check-certificate https://launchpad.net/plone/4.3/4.3.11/+download/Plone-4.3.11-r1-UnifiedInstaller.tgz
```
Depending in the option used for the download, the installer would be in the `/home/<username>/` directory if this `wget` command has been done from your home directory. 

### Install Plone
To continue the installation, in your terminal change directory into the folder containing the downloaded file then run the following command line to unpack the archive file.
```
tar -xf Plone-4.3.11-r1-UnifiedInstaller.tgz
cd Plone-4.3.11-r1-UnifiedInstaller
```
After changing to the extracted folder in your terminal, run this next command to install Plone:
```
sudo ./install.sh --target=/usr/local/Plone --build-python zeo
```
where `--target` is the parameter used to specify the path to the installation folder, `--build-python` to add and build Python package in your system, this is optional if Python already exist and finally `zeo` is the option to install Plone as a Client-Server application. Plone requires Python2.7 to work. Run `./install.sh --help` to get the full list of the available parameters and their meaning.

### Install Baobab LIMS
**1) Edit buildout.cfg**  

In the new folder created `/usr/local/Plone` exists another folder named `zeocluster`. Move to this folder by running this `cd /usr/local/Plone/zeocluster`.  This folder contains `buildout.cfg` configuration file. You can edit it by running `nano`:
```
sudo nano buildout.cfg
```
Find in the configuration file, the section starting with `eggs=`, and add `baobab.lims` and `bika.lims` to the existing entries. Bika LIMS is a dependency that Baobab LIMS needs to function. Some of modules in Baobab LIMS reference modules in Bika LIMS. Here the `collective.fingerpointing` package is also added for the audit log feature.
```
eggs =
    Plone
    Pillow
    bika.lims
    baobab.lims
    graphite.theme
    collective.fingerpointing
```
Add to the section `develop =` the path to your version of Baobab LIMS and BIKA LIMS that should be already downloaded into your local machine. By convention it is preferable to put the source code in `zeocluster/src` of your Plone installation folder.
```
develop =
    src/bika.lims
    src/baobab.lims
    src/graphite.theme     
```
Update the initial password for `admin` account by replacing 'xxxxxx' with your own password if you want:\
`user=admin:xxxxxx`

Add the following line to the buildout file. add it in the `[buildout]` section: index = https://pypi.python.org/simple/ because of the below warning.
> Warning:
> If you encounter the packages not found issue, add the following line, issue related to this: 
> https://github.com/BaobabLims/baobab.lims/issues/55

Add this line in the `[buildout]` section right before `extends =`:
```
index = https://pypi.python.org/simple/
```
Update `[client1]` and `[client2]` sections as below and change the port number if you want (e.g. 8081 or 8082):
```ruby
[client1]
<= client_base
recipe = plone.recipe.zope2instance
zeo-address = ${zeoserver:zeo-address}
http-address = 8081
zope-conf-additional +=
    <product-config collective.fingerpointing>
        audit-log ${buildout:directory}/var/client1/audit1.log
        audit-log-max-size 10485760
        audit-log-old-files 300
    </product-config>

[client2]
<= client_base
recipe = plone.recipe.zope2instance
zeo-address = ${zeoserver:zeo-address}
http-address = 8082
zope-conf-additional +=
    <product-config collective.fingerpointing>
        audit-log ${buildout:directory}/var/client2/audit2.log
        audit-log-max-size 10485760
        audit-log-old-files 300
    </product-config>
```
Add these two lines to `[versions]` section:
```prolog
collective.fingerpointing = 1.8
cairocffi = 0.9.0
```
Now save the file `buildout.cfg`.  

**2) Edit `zopetoolkit-1-0-8-ztk-versions.cfg`** 
 
Open this file `zopetoolkit-1-0-8-ztk-versions.cfg` and change this line as below and then save it:
```prolog
zc.lockfile = 1.4
```

**3) Download source code using `git clone`**  
Now move into the `src` directory in `zeocluster` and run these `git clone` commands from there:
```prolog
cd src
sudo -u plone_buildout git clone https://github.com/BaobabLims/bika.lims.git
sudo -u plone_buildout git clone https://github.com/BaobabPrecise/baobab.lims.git
sudo -u plone_buildout git clone https://github.com/BaobabLims/graphite.theme.git
```
**Note:** The baobab.lims should be cloned from **https://github.com/BaobabPrecise/baobab.lims.git** .
\
To make the export feature work, make sure to assign "write" permission on this folder "src/baobab.lims/baobab/lims/static/downloads/" to this group "plone_group" by running:
```prolog
sudo chmod g-s -R /usr/local/Plone/zeocluster/src/baobab.lims/baobab/lims/static/downloads/
sudo chmod g+w -R /usr/local/Plone/zeocluster/src/baobab.lims/baobab/lims/static/downloads/
```

**4) Run buildout to compile source code and install dependencies**  
Move back to the `zeocluster` folder, and run `bin/buildout`. Buildout will download and install all the declared dependencies.
```
cd ..
sudo -u plone_buildout bin/buildout
```

### Test your installation
First, assuming you are still at the `zeocluster` folder, you will need to start the zeoserver (this is the database process).
```prolog
sudo -u plone_daemon bin/zeoserver start
```
To start a Plone client in debug and foreground mode, run this command:
```
sudo -u plone_daemon bin/client1 fg
```
Note any error messages, and take corrective action if required.\
Normally we start a Plone client in the background mode as a service by running this command:
```prolog
sudo -u plone_daemon bin/client1 start
```
\
In your preferred browser, firefox or google chrome, run `http://localhost:8081/` or `http://localhost:8082/` and start working with Baobab LIMS. Enjoy it!\
\
In production mode, other important tools need to be installed and configured, like `Supervisorctl` and `nginx`. The following [article](http://docs.plone.org/manage/deploying/production/ubuntu_production.html) details the process to follow to add those tools cited before.