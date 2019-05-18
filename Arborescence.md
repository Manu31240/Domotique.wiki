Structure des arborescences des machines   

## Raspberry PI
home/pi   
├── airportShare/      
├── liveboxShare/     
│   ├── Arduino/   
│   │    └── phmeter/   
│   │         └── phmeter.ino           
│   ├── JeedomBkp/      
│   │    └── backup-Jeedom-3.2.16-20xx-xx-xx-xxhxx.tar.gz   
│   ├── jesuisla   
│   ├── Reolink/   
│   │    ├── camXXXXX   
│   │    │    └──YYYY/    
│   │    │        └──MM/   
│   │    │            └──DD/  
│   │    │                ├──camXXXXX_XX_20XXXXXXXXXXXX.jpg   
│   │    │                └──camXXXXX_XX_20XXXXXXXXXXXX.mp4   
│   │    │               
│   │    ├── camXXXXX   
│   │    └── camXXXXX         
│   └── RFLink_v1.1_r48/   
│        ├──RFLinkLoader.exe   
│        └──etc....   
├── Scripts/   
│    ├── Backup/    
│    │    ├──img-backup.sh      
│    │    └──backup20XXXXXX.log     
│    ├── MountSMB/  
│    │    └──verifMount.sh   
│    ├── Presence/     
│    ├── PurgeCam/   
│    │    ├──purgeFileCam.sh     
│    │    └──purge20XXXXXX.log     
│    └── Telegram/   
│         └──tg.sh   
└── tg/  
   
Python-2.7.3   
├── configure   
├── configure.in   
├── Demo   
│   ├── cgi   
│   │   ├── cgi0.sh   
│   │   ├── cgi1.py   
│   │   ├── cgi2.py   
│   │   ├── cgi3.py   
│   │   ├── README   
│   │   └── wiki.py   

[me@home]$ tree Python-2.7.3 --charset ascii | head -n 11  # ASCII only
Python-2.7.3   
|-- configure   
|-- configure.in   
|-- Demo   
|   |-- cgi   
|   |   |-- cgi0.sh   
|   |   |-- cgi1.py   
|   |   |-- cgi2.py   
|   |   |-- cgi3.py   
|   |   |-- README   
|   |   `-- wiki.py    
  
```sequence
Alice->Bob: Hello Bob, how are you?
Note right of Bob: Bob thinks
Bob-->Alice: I am good thanks!
​```