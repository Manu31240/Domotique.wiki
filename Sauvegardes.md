
|         Avantages         	|        Inconvenients       	|   
|:-------------------------:	|:--------------------------:	|   
|      complexité : 1/5     	| perte de donnée possible   	|    
| personnalisé à mon besoin 	| temps de remise en route   	|    
| économique et léger       	| système manuel            	|    


Important pour s'assurer de la bonne marche du système et reinstaller rapidement le Raspberry

Pour sauvegarder tout le Raspberry plusieurs sauvegardes entre en oeuvre :   
* la sauvegarde de la base de donnée Jeedom
* La sauvegarde des fichiers et de l'OS du Raspberry

En plus une image de base avec OS et Jeedom est déposée : Airport\Data\Jeedom\backupJeedomInit.tar.gz   

### Jeedom : sauvegarde   
~~Sauvegarde **quotidienne** de la base de donnée Jeedom sur le serveur Samba paramètré dans Jeedom : utiliser le DD de la Livebox~~   
Sauvegarde **quotidienne** de la base de donnée Jeedom.
Lancement du script `jeedom-backup.sh` qui copie le fichier tar.gz sur un montage de l'Airport.  
>HD livebox/XXXXX/JeedomBkp/backup-Jeedom-3.2.16-2019-xx-xx-xxhxx.tar.gz environ 35 minutes

**Jeedom : Sauvegardes**   
Emplacement des sauvegardes : backup   
Nombre de jours de mémorisation des sauvegardes : 7   
Taille totale maximale des sauvegardes (Mo) : 5000   
 
>Pour se connecter sur un partage Samba:   
`smbclient \\\\192.168.1.XXX\\[sharename] -U [username]`   

### Image disque
Image **hebdomadaire** de la SD Card sur Airport (Time Capsule de Apple). Utilisation d'un script shell et ordonnancement tous les lundis à 02h via la crontab.   
>Airport\Data\PI_Backups\bck-SDrspi*.img environ 20 minutes   

[img-backup.sh](https://github.com/Manu31240/Domotique/blob/master/Scripts/img-backup.sh)     

```
mkdir /home/pi/Scripts/Backup
cd /home/pi/Scripts/Backup
sudo nano img-backup.sh
sudo chown root:root img-backup.sh
sudo chmod +x img-backup.sh
```

Modif de la crontab :   
```
sudo crontab -e
# image disque tous les lundis à 2h
0 2 * * 1 /home/pi/Scripts/Backup/img-backup.sh
```

le script utilise Telegram pour envoyer un message lorsque le backup est successful ou failed   
[tg.sh](https://github.com/Manu31240/Domotique/blob/master/Scripts/tg.sh)     

```
mkdir /home/pi/Scripts/Telegram
cd /home/pi/Scripts/Telegram
sudo nano tg.sh
sudo chown root:root tg.sh
sudo chmod +x tg.sh
```

#### liens :
https://backports.debian.org/Instructions/   
https://certbot.eff.org/lets-encrypt/debianstretch-apache