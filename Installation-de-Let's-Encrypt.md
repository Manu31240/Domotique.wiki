
Permet d'avoir un accès externe sécurisé avec certificat
Suivre la procédure dans les liens. Avoir au préalable souscrit à une offre de DDNS (ex noip)  

```
sudo apt-get install certbot python-certbot-apache  
"Enter email address( used for urgent renewal and security notices) (Enter 'c' to cancel):" 
(A)gree/(C)ancel: A
(Y)es/(N)o: N
No names were found in your configuration files. Please enter in your domain
name(s) (comma and/or space separated)  (Enter 'c' to cancel): xxxxx.ddns.net
```

**Pour stopper les services Jeedom**
```
sudo systemctl start cron.service
sudo systemctl start apache2.service
sudo systemctl start mysql.service
```
**Jeedom : activer HTTPS - Configuration\Réseaux\activer Https :xxxxx.ddns.net Port:443**   

Pour vérifier son certificat : https://www.ssllabs.com/ssltest/analyze.html?d=xxxxx.ddns.net   

Renouveler automatiquement le certificat en ajoutant à la crontab:  
```
Crontabl -e  
0 3 1 */3 * /etc/certbot certonly >>/home/pi/ssl-renew.log  
``


#### liens :
https://backports.debian.org/Instructions/     
https://certbot.eff.org/lets-encrypt/debianbuster-apache