Suivre les commandes dans les liens pour l'installation.  
Pour recevoir des mails des ip ban et supprimer les erreurs Jeedom http.error :   
`[Sat Jun 06 08:44:27.248890 2020] [php7:error] [pid 1075] [client 68.183.134.134:57246] ...`
ajouter les paraètres suivants  
##Jail.local  
ignoreip = 127.0.0.1/8 ::1 192.168.1.xx 192.168.1.xx 192.168.1.xx


#### liens :
Installation :  
https://pimylifeup.com/raspberry-pi-fail2ban/
https://buzut.net/installer-et-parametrer-fail2ban/