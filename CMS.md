# 1.1 Welke CMS heb ik gekozen
Ik heb persoonlijk gekozen voor WordPress omdat het heel gebruiksvriendelijk is. Je vindt veel uitelg online aangezien het open source is.
Er zijn blijkbaar ook veel gratis plug-ins die je kunt gebruiken wat ook handig kan zijn en je werk kan inkorten.

# 1.2 Belangrijke concepten van de cms
WordPress maakt gebruik van de Gutenberg-editor deze editor zorgt voor de opmaak van de tekst fotos knoppen enz.
De achterliggende programmeertalen zijn PHP de hoofdtaal, MySQL voor de database, HTML CSS JS voor de opmaak.
Er zijn ook nog een aantal websites die WordPress gebruiken zo gebruikt The New Yorker en Mercedes-Benz en nog vele andere merken WordPress.

# 2.1 Opstart instructies cms

## 2.2 Map aanmaken
Start met je command prompt te openen en ga met cd naar de juiste map waar je je project wilt zetten.
Maak dan een mapje aan waar je project in komt te staan.
Navigeer daarna naar die map met cd.

![image](https://github.com/user-attachments/assets/a787253e-765e-4344-a784-cae15beaa8b2)

##  2.3 Maak een yml bestand aan.
Open vscode of kladblok en maak een yml bestand.
![image](https://github.com/user-attachments/assets/764baf96-7774-490c-a4a2-73c3a90fc319)

##  2.4 En schrijf de code voor de WordPress
![image](https://github.com/user-attachments/assets/89c716cf-66b9-4722-b1fe-6729a2cf74da)

##  2.5 Betekenis code
version: '3.1'
Geeft aan welke van docker het is.

 wordpress:
    image: wordpress G
Gebruikt de docker software en laat deze in je container draaien

    ports:
      - 8000:80
Geeft de poort weer van de site

environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: Xander
      WORDPRESS_DB_PASSWORD: Test
      WORDPRESS_DB_NAME: TEST
De Host laat de container verbinden met de database.
De user/password/name zijn de inloggegevens en de naam van de database

  db:
    image: mysql:5.7
Gebruikt de juiste versie van de sql

volumes:
  wordpress_data:
  db_data:
maakt named volumes aan voor de websitebestanden en de databestanden



# 2.6 Containers laten draaien
Run dit commando docker-compose up -d voor de containers te laten draaien.
![image](https://github.com/user-attachments/assets/6e25e621-521c-4f3f-aa7a-8e3b95efee52)


##  2.7 Checken of de container draait
Open Docker desktop en zoek naar de container hij zou aan moeten staan zie foto.
![image](https://github.com/user-attachments/assets/6411bc6d-8c48-430f-b590-ebcad7baba07)

##  2.8 WordPress openen 
Surf nu naar deze link http://localhost:8000 en dan zou je het startscherm van WordPress moeten zien.
Kies ook al de juiste taal
![image](https://github.com/user-attachments/assets/079b619d-3f92-4bc3-9106-2982c7fd3115)

##  2.9 Installatie van WordPress
Vul al je gegeven in die je moet ingeven op de pagina en klik daarna op Install WordPress.
![image](https://github.com/user-attachments/assets/463da03a-dc32-4bd2-93e5-e3cb27e458eb)


##  2.10 Klaar!
Na ingelogd te zijn kom je normaal gezien op deze pagina uit en heb je WordPress succesvol geinstalleerd
![image](https://github.com/user-attachments/assets/b452ed39-034a-4b77-b3db-c39d05ca2f0e)


# 2.11 Bronnen cms
 1. https://hub.docker.com/_/wordpress
 2. https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-with-docker-compose


# CV pagina 

## Page aanmaken
Op de startpagina van WordPress druk je op pages
![image](https://github.com/user-attachments/assets/b52714c9-b478-4623-939e-d4fe8f566219)

Klik op add page
![image](https://github.com/user-attachments/assets/9d3a1833-b18f-4187-940f-0c9655af0e50)

Hier kan je nu je CV beginnen maken
![image](https://github.com/user-attachments/assets/412f76d1-4612-4be2-beab-416263f36785)

# Resultaat
![image](https://github.com/user-attachments/assets/1f402bfa-3bc8-43f0-8f9c-0542ee52cae6)




