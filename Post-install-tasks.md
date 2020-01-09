# Post Installation Configuration of echoCTF

## Configuring a CTF through the use of "sysconfig" keys

## Setting up a very simple target

## Passing challenge and target data to echoCTF

## Administrative tasks

### Backing up your echoCTF GW server (OpenBSD)
A simple way to backup everything you might need from your echoCTF GW server. Change the commands below with your paths and stuff.

Note: The following commands assume that your db is named ets_ctf.

```
mysqldump -uroot -AYKER --add-drop-database --add-drop-table --hex-blob --triggers --tz-utc > echoctfgw_ayker.sql
mysqldump -uroot -KER --add-drop-table --hex-blob --triggers --tz-utc ets_ctf > echoctfgw_ker_ets_ctf.sql
mysqldump --complete-insert --extended-insert --hex-blob --tz-utc --no-create-db --no-create-info ets_ctf > echoctfgw_data_ets_ctf.sql
tar -czf echoctfgw_etc.tgz /etc
tar -czf echoctfgw_home.tgz /home
tar -czf echoctfgw_root.tgz /root
tar -czf echoctfgw_usr_local_sbin.tgz /usr/local/sbin
tar -czf echoctfgw_var.tgz /var/!(log)
```
### Changing DHCP ranges (OpenBSD)
### Changing web server certificates
### Configuring file upload size
### Standard packet filtering management (OpenBSD)
