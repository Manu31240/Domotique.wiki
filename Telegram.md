Il s'agit du paramétrage de Telegram en ligne de commande pour envoyer des messages par script shell.   
```bash
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install libreadline-dev libconfig-dev libssl-dev lua5.2 liblua5.2-dev libevent-dev make
git clone --recursive https://github.com/vysheng/tg.git && cd tg 
```
>le fichier /home/pi/tg/tgl/crypto/rsa_pem_openssl.c pose problème. Il faut le modifier par le fix [içi](https://github.com/cTapuk/tgl/commit/8462dc8f4a7f35349fc774e88af747730426befd#diff-b852d2cbff7b8a56669354ab2d8f506d)

Le plus simple utiliser fileZilla pour faire la modif du fichier ligne par ligne
L'ancien fichier est renommé en rsa_pem_openssl_old.c : 

```bash
$./configure && make
```

Utilisé lors de chaque script shell pour s'assurer de la bonne exécution:   
[tg.sh](https://github.com/Manu31240/Domotique/blob/master/Scripts/tg.sh) 


#### liens :
https://www.instructables.com/id/Telegram-on-Raspberry-Pi/