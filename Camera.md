La videosurveillance est basée sur des caméras Reolink toutes configurées de la même façon.  
Elles possédent toutes une SD Card de 15Go.  
Elles sont d'abord intégrées via l'apps mobile et le scan du qrcode puis paramétrées via le logiciel Reolink Client.  

Lorsque la caméra est enregistrée sur le réseau, son @ip est ajoutée dans le DHCP statique de la livebox.   
## Paramètres Reolink Client
UID : 192.168.1.XXX  
Port : 9000  
Username : admin  
Password : XXXXX  

### Settings
* Encode  
    [Stream Type] : Fluent  
    [Resolution] : 640x480  
    [Fram rate] : 6  
    [Maximum Bitrate] : 160  
    [H.264 Profile] : Baseline  
 * Network Status  
    [IP] : 192.168.1.XXX  
    [Mask] : 255.255.255.0  
    [Gateway Addr] : 192.168.1.XXX  
    [DNS1] : 192.168.1.XXX  
    [DNS2] : 192.168.1.XXX  
 * Network Setting
   [DHCP or Static] : Static
 * Email  
    [SMTP Server] : smtp.gmail.com  
    [SMTP Port] : 465  
    [Sender Address] : XXXXX.XXXXX@gmail.com  
    [Recipient Address] : XXXXX.XXXXX@wanadoo.fr  
    [Attachement] : Picture
 * FTP  
    [FTP Server] : 192.168.1.XXX  
    [Port] : 21  
    [Username] : pi  
    [Upload Directory] : /home/pi/liveboxShare/Reolink/camXXXXX
 * DDNS  
    [Type] : no-ip  
    [Server Domain] : XXXXX.ddns.net  
 * Others Setting  
    [Media Port] : 9000  
    [HTTP Port] : 818  
    [HTTPS Port] : 443  
    [Rtmp Port] : 1935  
    [Rtsp Port] : 554  
    [Onvif Port] : 8000  
 * Motion    
    [Sensitivity] : 31  
## Jeedom Caméra  
Un fois le plugin ajouté et configuré(il n'y a rien à faire), on ajoute une caméra.  
### Paramètres Equipement
Nom de l'équipement caméra : camXXXXX  
IP : //192.168.1.XXX:818  
Nom d'utilisateur : XXXXX  
Mot de passe : ••••••••••  
URL de snaphot:  
http://192.168.1.XXX/cgi-bin/api.cgi?cmd=Snap&channel=0&rs=wuuPhkmUCeI9WG7C&user=XXXXX&password=XXXXX  
URL du flux :  
rtsp://XXXXX@192.168.1.XXX:554//h264Preview_01_main  

#### liens :
https://reolink.com/wp-content/uploads/2017/01/Reolink-CGI-command-v1.61.pdf
https://support.reolink.com/hc/en-us/articles/360007011233-How-to-Capture-Live-JPEG-Image-of-Reolink-Cameras-via-Web-Browsers  
### Commentaire
la contrainte de n'avoir que le protocole ftp disponible sur la caméra pour envoyer les flux videos, oblige de monter un partage sur le raspberry.  
La capsule Airport d'apple ne supporte que SMB, pas de ftp possible.  
