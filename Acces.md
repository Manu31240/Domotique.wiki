En fonction des opérations à réaliser, on pourra êre amené à acceder aux éléments coeur du reseau domotique.  
* Jeedom en interface graphique mais aussi directement sur la machine.  
* A la livebox.  
* A la capsule de sauvegarde Airport.  
* Au bluepi  
* Au caméra

# Pour accéder à Jeedom plusieurs possibilités :  

## En interne
Pour accéder à Jeedom en local depuis un navigateur, il est plus facile de mettre en place un nom dns et ainsi accéder en toute simplicité avec le lien :  
```
http://house/
```
Pour cela, ajouter dans les paramètres de la livebox : 
Créer un nom DNS : [name] 
    **Livebox : Reseau\DNS** 
```
DNS:
raspberrypi-1	house	192.168.XX.XX
```
## En externe
Pour accéder à Jeedom depuis internet, il est necessaire d'avoir une @ip static.
Le choix c'est porté sur no-ip service gratuit.
```
http://XXXXXXX.ddns.net/
```

Créer un nom de domaine statique no-ip : (créer un hostname, noter son @ip pour la renseigner dans la livebox)
**Livebox : Reseau\DynDNS**  
 
|Service   	|Nom d'hôte/de domaine   	|Email utilisateur   	|Mot de passe   |   
|:--------:	|:------------------------:	|:--------------------:	|:------------:	|    
|No-IP      |	xxxxxx.ddns.net         |xxx.xxx@xxxx.fr        |*******        |   
  


# Pour accéder au raspberry plusieurs possibilités :  

## En interne
On accede au raspberry de manière classique avec une connexion ssh sur un terminal.
```
ssh pi@192.168.XX.XX
ssh pi@house
```
A cette étape il est important d'avoir activer le ssh sur le raspberry  
1. A l'installation:  
Si problème de ssh: connect to host 192.168.xx.xx port 22: Connection refused  
-->ajouter un fichier ssh bidon à la racine de la sd card
Si pb persiste supprimer le fichier du mac :/Users/Manu/.ssh/known_hosts
2. Lors de la configuration  
```
_Change User Password: Modifier le mot de passe de Pi : XXXXX_   
_Internationalisation Options :Change Timezone : Europe\Paris -Change Locale : [*] en_US.UTF-8 UTF-8 / fr_FR.UTF-8_   
_Interface Options : Enable SSH_   
```
et, d'avoir modifié le mot de passe par défaut  
Via ftp  
Après avoir installé ftp via la commande  
``sudo apt install proftpd``  
le port 22 est ouvert et en utilisant filezilla on peut transferer des fichiers.  


## En externe
Il est possible d'ajouter directement le port 22 ouvert sur internet depuis la livebox.  
Mais c'est très risqué puisque cela devient une porte d'entrée sur le reseau local.  
Il faut bien mesurer l'interet de pouvoir acceder au raspberry depuis l'exterieur.  
Une alternative consiste à passer par un tiers. Par exemple remote.it  


### liens
https://www.raspberrypi.org/documentation/remote-access/access-over-Internet/  

# Pour accéder a la livebox plusieurs possibilités :  
## En interne
il suffit de renseigner l'@ ip dans le navigateur.  
 `192.168.XX.XX`  
 de renseigner l'identifiant / mot de passe.  
## En externe
En cochant la case  Mon accès à distance, on a la possibilité de se connecter via une url sur la livebox :  
`https://109.220.xxx.xxx:xxxxx`  
Il est possible aussi d'y accèder via apps Ma Livebox en activant un compte au préalable sur le reseau local:  
Gestion à distance  activée  
1 compte autorisé : joanne.xxxx@xxx.fr  

# Pour accéder a l'Airport plusieurs possibilités :  
## En interne
A partir d'un mac grace aux partages reseaux Airport.  
A travers un terminal en montant une ressource cifs:  
`sudo mount -t cifs //192.168.1.XX/Data/xx /xxxx -o credentials=xxxx,auto,sec=ntlm,vers=1.0`  

## En externe
Il n'est pas possible d'ouvrir la capsule directement sur internet.  

# Pour accéder à Bluepi plusieurs possibilités :
## En interne  
```
ssh pi@192.168.XX.XX
ssh pi@bluepi
```  
## En externe
  
# Pour accéder aux caméras plusieurs possibilités :
## En interne  
* via l'apps Reolink sur mobile 
* via le logiciel Reolink Client  


## En externe
* via l'apps Reolink sur mobile  
* via Jeedom et le plugins camera (cf Camera)    
* via le nom de domaine xxxxx  
    Ajouter une regle de NAT sur la livebox pour pointer sur le web server d'une camera.  
    `Web Cam Server	xxx	xxx	TCP	PC-23`  
  	PC-23 : @camEntrance.  
    `http://xxx.ddns.net:xxx`  
* via le logiciel Reolink Client  