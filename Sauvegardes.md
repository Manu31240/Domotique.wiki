
|         Avantages         	|        Inconvenients       	|   
|:-------------------------:	|:--------------------------:	|   
|      Complexité : 1/5     	| perte de donnée possible   	|    
| personnalisé à mon besoin 	| temps de remise en route   	|    
| économique et léger       	| pas un système automatique 	|    


Important pour s'assurer de la bonne marche du système et reinstaller rapidement le Raspberry

Pour sauvegarder tout le Raspberry plusieurs sauvegardes entre en oeuvre :   
* les sauvegardes de la base de donnée Jeedom
* Les sauvegardes des fichiers et de l'OS du Raspberry

### Jeedom : sauvegarde serveur Samba   
Sauvegarde **quotidienne** de la base de donnée Jeedom sur le serveur Samba paramètré dans Jeedom : utiliser le DD de la Livebox   

**Jeedom : Sauvegardes**   
Emplacement des sauvegardes : backup   
Nombre de jours de mémorisation des sauvegardes : 7   
Taille totale maximale des sauvegardes (Mo) : 5000   
 
>Pour se connecter sur un partage Samba:   
`smbclient \\\\192.168.1.XXX\\[sharename] -U [username]`   

### Image disque
Image **hebdomadaire** de la SD Card sur Airport (Time Capsule de Apple). Utilisation d'un script shell et ordonnancement tous les lundis à 02h via la crontab.   
[img-backup.sh](https://github.com/Manu31240/Domotique/Scripts/img-backup.sh)     

```
$ mkdir /home/pi/Scripts/Backup
$ cd /home/pi/Scripts/Backup
$ sudo nano img-backup.sh
$ sudo chown root:root img-backup.sh
$ sudo chmod +x img-backup.sh
```

Modif de la crontab :   
```
$ sudo crontab -e
# image disque tous les lundis à 2h
0 2 * * 1 /home/pi/Scripts/Backup/img-backup.sh

````

le script utilise Telegram pour envoyer un message lorsque le backup est successful ou failed   
[tg.sh](https://github.com/Manu31240/Domotique/Scripts/tg.sh)     

```
$ mkdir /home/pi/Scripts/Telegram
$ cd /home/pi/Scripts/Telegram
$ sudo nano tg.sh
$ sudo chown root:root tg.sh
$ sudo chmod +x tg.sh
````

#### liens :
image de base avec OS Raspbian et Jeedom :    
lieux de stockage des sauvegardes Jeedom de la base donnée   
lieux de stockage des images .img de la SD Card   