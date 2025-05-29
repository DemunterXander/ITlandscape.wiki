# 1.1 Inleiding MongoDB
MongoDB is een database die geen sql gebruikt, maar documenten opslaar in  een json achtig formaat.
Het heeft goede ondersteuning en er is geen vaste tabelstructuur.

# 1.2 Praktishe toepassingen MongoDB
1. loging systemen
2. E-commerce catalogi
3. IoT-toepassingen
4. Real-time analyses

# 2.1 Installatiegids MongoDB 
## 2.2 mappen aanmaken
Open je command prompt en navigeer naar de juiste map waar je project moet komen te staan.
![image](https://github.com/user-attachments/assets/4c4309fb-5a48-4398-9c5b-082c01c055c4)

Maak daarna via dit command: "notepad docker-compose.yml" een notepad yml aan in die map.
![image](https://github.com/user-attachments/assets/c9fd6551-747a-46e3-8c04-0a1f131f5f6b)

## 2.3 YML aanmaken
Nu je bestand is aangemaakt kan je onderstaande code erin plakken.
!!Vergeet het bestand niet op te slagen!!
Bron: https://hub.docker.com/_/mongo
![image](https://github.com/user-attachments/assets/2ed521b4-de5b-49ac-b241-1bdf55a4f4ad)

## 2.4 MongoDB opstarten
Start MongoDB op door dit commando: docker compose up -d uit te voeren in je command prompt
![image](https://github.com/user-attachments/assets/2159e8a9-a188-4498-83b0-dd846f8eb86d)

Open nu je localhost http://localhost:8081 en als je op dit scherm komt heb je MondoDB succesvol geinstalleerd.
![image](https://github.com/user-attachments/assets/92d324ca-a0c3-4276-8d94-f143c0f4ea08)



## 2.5 Foutcodes
Als je MongoDB niet opstart kan je altijd deze tips uitvoeren
1. Check of je Docker desktop openstaat
2. In het yml betsand staat er helemaal van boven een versie deze mag eventueel weg moest het bestand niet werken.
3. Werk heel de installatie van het begin tot einde in dezelfde command prompt

# 2.6 Docker Commandos voor MongoDB container
1. container opstarten: docker compose up -d
2. Container stoppen: docker compose down
3. Toont actieve containers: docker ps
4. MongoDB-shell openen: docker exec -it mongo mongosh
5. Container herstarten: docker restart mongo
6. Container verwijderen: docker rm mongo

# 3.1  Beheer
## Backups maken
In MongoDB kan je backups maken van je database met commands die heel je database in een map in de container zetten.

-docker exec mongo mongodump --out /data/backup

Deze command maakt een nieuwe map in de container en transporteert de hele mongo data erin

-docker cp mongo:/data/backup ./backup

Maakt een map op je computer zelf en zet daar de backup in.

# 3.2 Persistente opslag met Docker Volumes

Voeg dit toe aan je docker compose
![image](https://github.com/user-attachments/assets/4b168f11-d6b6-4264-8ae3-0acca9e24c15)

Open nu je terminal en typ dit command om het compose bestand op te starten 

docker compose up -d
![image](https://github.com/user-attachments/assets/c42db5f0-2241-4e3e-8bea-553b39bb2bbe)

Voor te kijken waar hte volume op je pc staat gebruik je 

docker volume inspect mongodb_data










