_l'installation :  
 `wget -O- https://raw.githubusercontent.com/jeedom/core/master/install/install.sh | sudo bash`_  
**Jeedom : 1ere connexion - login: admin pwd: admin** 
  
**Jeedom : changer mot de passe - Profil\Admin\Sécurité\ XXXXXX**  
 
**Jeedom : associer  compte market - Configuration\Misesàjour\Market user: XXXXX pwd: XXXXX**

**Jeedom : Réglages\Système\Configuration\Information**
    Latitude : xx.xxxxx  
    Longitude : xx.xxxxx  

**Jeedom : Réglages\Système\Configuration\Réseaux**   
    Accès Interne : Protocole : 192.168.1.XXX:80   
    Accès Externe : Protocole : XXXX.ddns.net:443   
    Désactiver la gestion du réseau par Jeedom (sinon dans Analyse\Santé\Configuration réseau externe apparait en KO)  

**Jeedom : Réglages\Système\Configuration\Logs**
    Commande sur Batterie en Warning : sélectionner la commande Telegram
    Commande sur Batterie en Danger : sélectionner la commande Telegram
    Commande usr Warning: sélectionner la commande Telegram
    Pour les logs: privilégier le mode Aucun et lever le niveau en cas de problème 

**Jeedom : Réglages\Système\Configuration\Liens**     
  Profondeur pour les scénarios : 5  
  
**Jeedom : Réglages\Système\Sauvegardes**
     Emplacement : backup  
     Rétention temporelle : 7  
     Taille totale maximale : 5000  

## Creation des Objets  
Choix de n'avoir qu'un niveau hiérarchique : Maison  
Puis par pièce ou par type:  
Bureau, Chambres, Cuisine, Etage, Salle de bain, Salon, Jardin, Piscine, Vmc, Détecteurs de Fumées, Autre, Caméra.  
Un objet à part Design pour ranger les virtuels de la vue Design  



## Plugins: Gestion des plugins

###Telegram
Créer un équipement:
* Nom de l'équipement Telegram : XXXBot  
* Objet parent : Maison
* Bot Token : obenu en tapant la commande `/mybots` sur BotFather  
* Créer automatiquement les nouveaux contacts  
Il faut ensuite envoyer un message avec le bot sur mobile pour voir apparaitre les contacts  

###Z-Wave  
Port clé Z-Wave : Raspberry pi (/dev/tty/AMAO)     
Port du Serveur (laisser vide par défault) : 8083  
Port clé stick SUB gen 5 : Auto   

###Weather  
https://home.openweathermap.org/users/sign_in  
Compte :xxx.xxx@gmail.com  
Créer un clé api :  https://home.openweathermap.org/api_keys  

#### liens :
Pour l'installation de Jeedom, se référer au site:  
https://doc.jeedom.com/fr_FR/installation/rpi  
Pour la configuration du bot Telegram:  
https://www.maison-et-domotique.com/70896-piloter-jeedom-avec-telegram/   
