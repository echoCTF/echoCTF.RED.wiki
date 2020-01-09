# echoCTF Installation (OpenBSD)

## Big picture
### Clone the echoCTF gateway repository
```
git clone git@github.com:echoCTF/echoCTF-gw.git
```

### And then perform the following steps


1. Install ansible
```
PKG_PATH=http://local.mirror/pub/OpenBSD
pkg_add ansible py-netaddr
```
2. Choose your basic settings and modify accordingly by editing `config/settings.yml`
3. Run `ansible-playbook ctfgw.yml` to configure the basic settings needed for echoCTF
4. Edit and modify `config/applications.yml` to your liking
5. Run `ansible-playbook applications.yml` to configure basic application on the system
6. Edit and modify `config/moderators.yml` to your liking
7. Run `ansible-playbook moderators.yml`
8. Edit and modify `config/red.yml` to your liking
9. Run `ansible-playbook red.yml`
10. Edit and modify `config/blue.yml` to your liking
11. Run `ansible-playbook blue.yml`
12. Run `ansible-playbook nodejs.yml`
13. Reboot the system

Editing the configuration files might not be a trivial task for the way you want to install echoCTF. No worries though, as most configuration options will be described below.

## Configuration files
The installation configuration files reside in the `config` directory of the repository. Being *installation configuration files*, they are only used during the installation. Changing these files after the installation of echoCTF, will not affect anything unless you run the installation playbooks again (which should work, but it is not proposed, nor supported).

### config/settings.yml
This is the most important configuration file. Even if you want the simplest installation of echoCTF, a fair amount of changes should be made here, as network information and configuration is configured here.

The first part of the configuration file is where specific version information is passed for the most critical required packages. This is heavily dependent on the version of OpenBSD echoCTF is being installed on.

### config/applications.yml
Configuration of back-end services is performed through this file. The default values should work if you do not want to do complicated configuration. Most of the configuration is service specific (php.ini, my.cnf etc.) and is used in order to create the configuration files themselves with your preferences.
Some variables set on `config/settings.yml` are used here, so please do not edit anything between double brackets (e.g. {{DMZ.ifname}}) unless you really know what you are doing and that you're on your own...
The `rcctl` section is the back-end services start-up configuration and in most case the only variable you might need to change is the name(s) of one or more of the services (e.g. change name='php56_fpm' to name='php_fpm' if that is the executable name of php_fpm you chose to install).
Finally, the details of the echoctf user is configured in the `users` section. The name and home directory of this user must NOT be changed. Please choose a password wisely!!

### config/moderators.yml

### config/red.yml

### config/blue.yml
