Pour copier les fichiers de sauvegardes et les fichiers des snapshots des caméras, j'ai besoin d'un disque partagé.   
J'utilise le disque dur de 1To de la livebox.   
```
sudo nano /etc/fstab
//192.168.1.XXX/XXXXX  /home/pi/liveboxShare  cifs  username=XXXXX,sec=ntlm,password=XXXXX,defaults,auto,vers=1.0   0   0
```
Vérification que le montage est bien fait. Je teste tous les jours la presence du fichier `jesuisla` sur liveboxShare.
[verifMount.sh](https://github.com/Manu31240/Domotique/blob/master/Scripts/verifMount.sh) 
```
sudo crontab -e
# verif montage smb liveboxShare pour cam
5 9 * * * /home/pi/Scripts/MountSMB/verifMount.sh
```
  
#### Commentaire:
Article périmé du fait du changement de la livebox pour une livebox fibre sans disque dur.  

