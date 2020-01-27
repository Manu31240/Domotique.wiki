Le besoin est apparu avec la volonté de mettre des sondes Miflora dans le jardin pour  
 * arroser le potager  
 * arroser le gazon 
    
Avec d'un coté le % d'humidité, le degré de fertilisant et de l'autre les données météo, je peux arroser de maniére optimisée.  
La position du Raspberry et des sondes m'obligent à ajouter une antenne bluetooth.

##### Matériel  
|Matériel              |  €  |
| ---                  | --- |
|Raspberry PI 1B       |     |   
|Antenne 12dbi         |14€  |  
|Clé USB Bluetooth Sena|36€  |  
|Sonde MiFlora         |20€  |

```
sudo apt-ugrade
sudo apt-update
```

Pour que le plugin puisse ecrire les fichiers il faut changer les droits du repertoire :
`sudo chown -R pi:pi blea`  
>Si le script ne se lance pas sudo sh ./install.sh

Bien suivre la procédure et surtout mettre à jour : 
```
sudo pip install bluepy --upgrade ( c'est long)
pip install --upgrade bluepy
pip show bluepy
pip2 install --upgrade bluepy
```
On lance bluetooth et on connecte les devices
```
sudo bluetoothctl
scan on
connect C4:7C:8D:6A:38:47
connect C4:7C:8D:6A:42:77
```

### liens
https://www.maison-et-domotique.com/73252-raspberry-pi-zero-w-realiser-antenne-bluetooth-blea-jeedom/  

#### Commentaire:
Les sondes sont fragiles et se cassent facilement dans la terre. Le système est à améliorer.  
