>_image dispo : 2018-06-27-raspbian-stretch-lite_  [source Raspbian](https://www.raspberrypi.org/downloads/raspbian/)  
_image dispo : 2020-02-13-raspbian-buster-lite_
 
 La procédure d'installation change suivant raspberry PI3 ou PI4 pour installer raspbian sur SSD
Utiliser SD Card Formatter pour formater la carte SD  
Utiliser ApplePi Baker pour enregistrer l'image sur la SD card (prévoir une carte de 16Go)   
Pour le SSD sous mac :  
    * Verifier le nom du disque grâceà l'utilitaire de disque mac : exemple JMicron Generic Media=disk3  
    * Formater le disque : `diskutil eraseDisk FAT32 USBJC /dev/disk3`
    * Démonter le disque : `sudo diskutil unmountDisk /dev/disk3`  
    * Copier la version de dedian : `sudo dd if=2020-02-13-raspbian-buster-lite.img of=/dev/disk3`

Connection ssh :
    * Ajouter un fichier ssh.txt à la racine  
    * Sous mac, supprimer le fichier `/Users/XXX/.ssh/known_hosts` 

Fixer l'adresse sur la livebox : 192.168.1.XXX  **Livebox : Reseau\DHCP\Baux DHCP statiques**   

Ouvrir les ports :   
* 8083 par defaut port  URL jeedom Zwave   
* 80 accès interne http   
* 443 accès externe https
 **Livebox : Reseau\NAT/PAT**   

Créer un nom DNS : [name] 
    **Livebox : Reseau\DNS**   
       
Créer un nom de domaine statique no-ip : (créer un hostname, noter son @ip pour la renseigner dans la livebox)
**Livebox : Reseau\DynDNS**  
 
|Service   	|Nom d'hôte/de domaine   	|Email utilisateur   	|Mot de passe   |   
|:--------:	|:------------------------:	|:--------------------:	|:------------:	|    
|No-IP      |	xxxxxx.ddns.net         |xxx.xxx@xxxx.fr        |*******        |   
```
ssh pi@name (Par défaut user=pi password=raspberry)
sudo raspi-config
```
>_Change User Password: Modifier le mot de passe de Pi : XXXXX_   
_Change hostname :   _    
_Internationalisation Options :Change Timezone : Europe\Paris -Change Locale : [*] en_US.UTF-8 UTF-8 / fr_FR.UTF-8_   
_Interface Options : Enable SSH_   
_Update_   
_Finish_   
```
sudo apt-get update (=au moins 30min sur PI1)
sudo apt-get upgrade (= env 5min)
sudo passwd root (même pwd que pi)
sudo nano /etc/sudoers (pour mettre pi en sudo)
sudo nano /etc/dphys-swapfile changer la valeur CONF_SWAPSIZE=1024
sudo halt
mkdir airportShare
mkdir /home/pi/Scripts
mkdir /home/pi/Scripts/Backup
```

Installer ZSH pour plus de faciliter pour les commandes en lignes:  

#### liens :
https://doc.jeedom.com/fr_FR/installation/rpi  
Pour le PI3:  
https://domotique123.com/comment-installer-jeedom-sur-un-ssd/      
Pour le PI4:  
https://www.domo-blog.fr/configurer-boot-ssd-raspberry-pi-4-box-domotique-jeedom-performante-fiable/ 
Pour installer zsh:  
https://www.uberbuilder.com/oh-my-zsh-on-raspberry-pi/
 
