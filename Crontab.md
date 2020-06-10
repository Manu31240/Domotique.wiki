
#Paramètre de la Crontab
`sudo crontab -e`

Ajout des lignes ci-dessous pour lancer les scripts:   

```
# image disque tous les lundi à 2h
0 2 * * 1 /home/pi/Scripts/Backup/img-backup.sh
# copy des sauvegardes jeedom sur airport tous les jours à midi
0 12 * * * /home/pi/Scripts/Backup/jeedom-backup.sh
# verif des services jeedom tous les jours à minuit
0 0 * * * /home/pi/Scripts/Monitor/jeedom-monitor.sh
# verif de la place disque 2 fois par jour à 10h et à 16h
0 10 * * * /home/pi/Scripts/Monitor/freespace-monitor.sh
0 16 * * * /home/pi/Scripts/Monitor/freespace-monitor.sh
# verif reseau 2 fois par jour à 10h05 et à 16h05
5 10 * * * /home/pi/Scripts/Monitor/ping-monitor.sh
5 16 * * * /home/pi/Scripts/Monitor/ping-monitor.sh  
# renouvellement du certbot
0 3 1 */3 * /etc/certbot certonly >>/home/pi/ssl-renew.log
```