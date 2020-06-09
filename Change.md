Reference des sauvegardes les plus importantes pour le projet:

# Archives
  Dans le repertoire /Data/Archives du airport:  
  **2018-06-27-raspbian-stretch-lite.img:** Version de Raspbian utilisée  
  ---
  **bck-SSDrspi20200302.img:** Sauvegarde SSD contenant Jeedom  
    * airportShare  
    * airportShare2  
    * Scripts  
      
      Telegram  
      img-backup  
      
    * Version Jeedom 3.2.16, 8 erreurslog, 31 capteurs (congelateur hs) 
    * Plugins :bluetooth, homebridge, rflink, veolia, surveillance, ios cloud débranchés   
    * install de zsh
    * ajout de scripts monitor  
    * correction des logs - 0 log restant  
    * re-inclusion des capteurs présumé mort ou remontant des mauvaises infos  
  ---
  **bck-SSDrspi20200406.img:** Jeedom 3.3.39  
    * maj de tous les plugins  
    * ajout capteur eclairage exterieur jardin coté piscine  
    * remise en route RFLink
  
  **bck-SSDrspi20200427.img:** Jeedom 3.3.39  
    * ajout capteur porteGarage    
    * ajout capteur mouvementGarage  
  ---
    * organisation dashboard  
    * remise en service widget
    * ajout scenario 57
  ---  
  **bck-SSDrspi2020xxxx.img:** Jeedom 3.3.39  
      * ajout capteur porteGarage    
      * ajout capteur mouvementGarage  
      * ajout capteur d'innondation cave
          
    ---
      * organisation dashboard  
      * refonte scenario ordonnanceur, fitration piscine, arrosage gazon
      * desactivation des scenarios pour des virtuels
      * suppression des variables inutiles et desactivation des scenarios non plannifié  
      * suppression des plugins localiser, heliotrope, suivi conso
      * probleme de performance : les ordres zwave (principalement provenant de scenario) ne sont pas excuter.  
        En live ça marche mieux. 
        Constat : saturation du swap et swapiness. Beaucoup d'erreur ZW_SEND_DATA  
            ○ Passage en mode synchrone pour les scenarios les plus critiques  
            ○ Cocher AUCUN dans /Configuration/Logs pour tous les plugins
          	○ Choisissez AUCUN dans l'onglet Général de chaque scénario

    ---  
  
    
  **backup-Jeedom-3.3.39-2020-04-06-07h12.tar.gz**
    * backup de la base de données Jeedom
    
    
    
    
    
    
    
    
       
      
