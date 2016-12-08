##Vagrant: Changing the apache user and group

###Open apache config file  
```
nano /etc/apache2/apache2.conf
```
Press `ctrl+w` and type "User"
###Replace the following lines:  
```
User ${APACHE_RUN_USER}  
Group ${APACHE_RUN_GROUP}
```  
with next lines:
```
User vagrant
Group vagrant
```
###Finally, restart the apache  
```
/etc/init.d/apache2 restart
```