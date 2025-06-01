# Inleiding tot Docker 1.0
## 1.1 Wat is Docker.
Docker is een open-source platform voor het ontwikkelen van applicaties in een sandbox. Zijn lichtgewicht gevirtualiseerde omgevingen zijn ook bekend als containers.
Docker zorgt ervoor dat ontwikkelaars hun software lokaal of op een server kunnen maken.
Docker heeft ervoor gezorgd dat containers gestandialiseerd zijn.

## 1.2 Hoe werkt Docker
Docker werkt met containers deze hebben herbruikbare dependencies en meer. Vervolgens kun je de containers overal deployen zonder je zorgen te maken over compatibiliteitsproblemen.

## 1.3 Waarom wordt Docker gebruikt?
Docker wordt gebruikt om aplicaties te maken, en aan te passen ook kan je Docker gebruiken voor het gebruiken van draagbare en lichtgewicht containers. 
Docker is vooral bekend voor zijn containers ze bestaan al 10 jaar maar Docker heeft het industriestandaart ervan gecreërd. Docker containers zijn ook heel makkelijk te gebruiken waardoor ze zeer geliefd zijn.
Veiligheid speelt ook een grote rol in waarom Docker veel gebruikt wordt, zo worden aplicaties automatish geïsoleerd.
Containers gebruiken ook de kern van het besturingssysteem dat al draait, waardoor je voor elke applicatie geen apart besturingssysteem nodig hebt, daardoor werken je apps sneller en bespaar je op server- en licentiekosten.

## Historie van Docker
Docker werdt in 2013 opgericht door het bedrijf Dotcloud.
Het bedrijf bouwde voort op bestaande containers van Linux en maakte ze veel gebruiksvriendelijker.
Sinds dan is docker 1 van de meest belangrijke tools in softwareontwikkeling.

# Instalatie instructies 2.0
In deze instructiegids vindt je de volledige instructies voor het installeren van Docker.
Veel succes!
## Stap 2.1
Installeer Docker Dekstop via deze link: https://www.docker.com/products/docker-desktop/.

Druk op de rood omleinde knop kies de juiste versie en Download Docker Desktop.
![Downloadpagina](https://github.com/user-attachments/assets/4688fb06-bef6-4cc9-b818-cd603427470d)

## Stap 2.2
Nadat Docker geinstalleerd is mag je het openen.

![image](https://github.com/user-attachments/assets/fa445e91-da73-4030-ba1e-2c9762742a79)

## Stap 2.3
Klik op ok
![image](https://github.com/user-attachments/assets/ead6e99d-af73-4638-8041-1c604da7bcb8)

En wacht tot Docker geinstalleerd is, dit kan een tijdje duren.
![image](https://github.com/user-attachments/assets/593a11b1-72d4-41c6-9a3a-03a0f853e98d)

Na het installeren druk je op close.
![image](https://github.com/user-attachments/assets/f9da923a-7393-45c5-ac9d-5c12af1e4a25)

## Stap 2.4
Zoek naar de app Docker Desktop en open het.
![image](https://github.com/user-attachments/assets/d9136f87-ab39-4733-948e-4342d6078282)

## Stap 2.5

Accepteer de gebruikersvoorwaarden
![image](https://github.com/user-attachments/assets/04c77d50-9ee5-4e11-96b9-afe90c7a07ba)

## Stap 2.6

Log in of maak een account aan.
![image](https://github.com/user-attachments/assets/1da9526c-5dbe-4d63-9a6a-41f0185822ca)

## Stap 2.7

Beantwoord de vragenlijst en ga verder.
![image](https://github.com/user-attachments/assets/ffbae281-ef69-4221-9111-00c08a161f0b)

## Stap 2.8 

Proficiat! U heeft Docker succesvol geinstalleerd
![image](https://github.com/user-attachments/assets/5e2860ff-f30c-43c1-b000-b07792debe72)





# Basiscommando's Docker

## docker --version
Dit commando geeft de geinstalleerde versie die je op dat moment hebt.
![image](https://github.com/user-attachments/assets/b51358f6-b755-41b3-952d-470f29aadd35)

## docker info
Laat je alles zien over de installatie van Docker.

![image](https://github.com/user-attachments/assets/068bf5e8-ff5b-4a23-aa8d-01cace1c931d)

## docker help
Toont ale de beschikbare commando's die je kan gebruiken.

![image](https://github.com/user-attachments/assets/9f9a9efb-4c23-4c94-92b1-c9801b9a6505)

## docker pull nginx        
download een image voor op de webserver 

![image](https://github.com/user-attachments/assets/a1066a09-d7ff-45e2-9848-48501dcb8b44)

## docker run -d -p 8080:80 nginx
Maakt een nieuwe docker container aan. 
![image](https://github.com/user-attachments/assets/e327fd3d-c4b1-4149-8324-080f7abcacd6)
Hier zie je de container die je aangemaakt hebt.
![image](https://github.com/user-attachments/assets/41b7930b-a2e6-48b5-a520-aa63abeb8d36)

## Docker run hello-world
Kijkt of Docker correct is geinstalleerd 
![image](https://github.com/user-attachments/assets/4ea75918-d5ca-47ff-98e8-8b09923b1ffc)

## docker run -dp 80:80 docker/getting-started
start een docker-tutorial in een nieuwe container.

![image](https://github.com/user-attachments/assets/803b3fd7-4793-49be-b6b3-5313c2c0e4ae)
![image](https://github.com/user-attachments/assets/fc55cd58-9a90-4cba-b629-de7527c3a89f)


## docker images
Toont een lijst van alle gedownloade images op je systeem
![image](https://github.com/user-attachments/assets/6a085c78-3772-4b24-af0e-b28cdc654960)

## docker stop <container_id>
Vul in het rode vak de naam van je container in, door de naam daar in te geven stopt de contaziner met runnen
![image](https://github.com/user-attachments/assets/baa9a6aa-9dd9-4ed3-946b-ed045823482d)

# docker rm <container_id>
Verwijderd een niet actieve container van je systeem
![image](https://github.com/user-attachments/assets/6d198a5d-9693-47be-99e5-c5a744e92b73)




## Docker ps
Met dit commando kun je zien welke containers er draaien in jouw docker 

![image](https://github.com/user-attachments/assets/06bf5708-1de6-4c86-b807-65c99967f760)


## Docker ps -a
Laat alle containers zien ook degene die niet actief zijn

![image](https://github.com/user-attachments/assets/1745c0e3-b122-47bb-a8aa-f6359315487f)




# 4.1 Dockerfile's
## 4.2 Wat is een Dockerfile
Een Dockerfile is een bestand met allemaal instructies die Docker gebruikt om een Docker image te maken.
Dockerimage is een softwarepakket om applicaties op te draaien, Docker file wordt dus gebruikt om deze images op te bouwen.

## 4.3 Voorbeeld Dockerfile

![image](https://github.com/user-attachments/assets/ad8d407d-a065-47e0-8366-315524ee27a0)

### FROM node:18-alpine
Start een basisimage op die node.js bevat gebasseert op alpine. Dit is de omgeving waar je app gaat draaien.

### WORKDIR /usr/src/app
Dit zet de workdirectory in de container. Workdirectory is een map waar alle commandos binnen worden uitgevoerd

### COPY package*.json ./
Zet alle package.json bestanden over naar de werkdirectory

### RUN npm install
Installeerd alle npm dependencies

### COPY . .
Kopieerd de rest naar de workdirectory.

### EXPOSE 3000
Geeft de poort aan waar de container draait.

### CMD ["npm", "start"]
Wordt gebruikt als de container start start de app met het npm commando


# Docker Compose

## Wat is Docker compose
Docker compose wordt gebruikt om meerdere containers samen in 1 applicatie te beheren.
Het laat je meerdere containers tegelijkertijd starten voor bv een database.

## Voorbeeld docker compose
![image](https://github.com/user-attachments/assets/2fec34b0-2f0d-439f-a8df-f76518f28518)

version: '3.1' Geeft aan welke van docker het is.

wordpress: image: wordpress G Gebruikt de docker software en laat deze in je container draaien

ports:
  - 8000:80
Geeft de poort weer van de site

environment: WORDPRESS_DB_HOST: db WORDPRESS_DB_USER: Xander WORDPRESS_DB_PASSWORD: Test WORDPRESS_DB_NAME: TEST De Host laat de container verbinden met de database. De user/password/name zijn de inloggegevens en de naam van de database

db: image: mysql:5.7 Gebruikt de juiste versie van de sql

volumes: wordpress_data: db_data: maakt named volumes aan voor de websitebestanden en de databestanden






