
Permet d'avoir un accès externe sécurisé avec certificat
```bash
sudo systemctl stop cron.service
sudo systemctl stop apache2.service
sudo systemctl stop mysql.service
sudo a2enmod ssl
```
   
   
```bash
deb http://deb.debian.org/debian stretch-backports main
sudo apt-get update
sudo apt-get -t stretch-backports install "package"
sudo apt-get install python-certbot-apache -t stretch-backports
sudo certbot --apache
Enter email address (used for urgent renewal and security notices) (Enter 'c' to cancel): 
(A)gree/(C)ancel: A
(Y)es/(N)o: N
No names were found in your configuration files. Please enter in your domain
name(s) (comma and/or space separated)  (Enter 'c' to cancel): xxxxx.ddns.net
```
```bash
sudo systemctl start cron.service
sudo systemctl start apache2.service
sudo systemctl start mysql.service
````
**Jeedom : activer HTTPS - Configuration\Réseaux\activer Https :xxxxx.ddns.net Port:443**   

Pour vérifier son certificat :https://www.ssllabs.com/ssltest/analyze.html?d=xxxxx.ddns.net   

#### liens :
https://backports.debian.org/Instructions/     
https://certbot.eff.org/lets-encrypt/debianstretch-apache