# 1.1 CI/CD pipeline
## 2.2 Wat is CI/CD
CI/CD staat voor
-Continuous Integration (CI) 
-Continuous Deployment (CD) 
Ze vormen een procces dat softwareontwikkeling sneller en makkelijker maakt.

### 2.3 Wat is Continuous Integration (CI) 
Dit betekent dat develepors hun code dagelijks of om de zoveel changes hun code pushen naar de repo in bv Github.
Er wordt dan automatish gechecked of er fouten etc. zijn. Zo kan het zijn dat je met 2 werkt en je pushed allebei iets dat niet bij elkaar past waardoot het programma kapot gaat maar CI haalt de fouten eruit.

### 2.4 Wat is Continuous Deployment (CD) 
Dit zorgt ervoor dat code die gecontroleerd is op fouten na het pushen automatish wordt gestuurd naar een live omgeving of een testomgeving om te testen.
CD wordt soms ook opgesplitst in 2 delen zo heb je 
- Continuous Delivery = code is klaar om uitgerold te worden dit gebuert wel handmatig.
- Continuous Deployment = uitrol gebeurt volledig automatisch.

### 2.5 Voordelen van CI/CD
1.Sneller detecteren van fouten (door de tests worden de fouten automatish gevonden) 
2.Makkelijker samenwerken in teams (code wordt snel samengevoegd)
3.Snellere feedback voor de ontwikkelaars (Meteen zien of je code fouten heeft)
4.Sneller ontwikkelen (Elke wijziging wordt direct gedeployed)

# Deel 1 CI/CD

## Github bestand
Begin met bij de code te gaan kijken naar de knop create file en druk erop.
![image](https://github.com/user-attachments/assets/2e7099e5-aa1f-4973-bac2-87db5819ff9f)

geef je bestand een naam en maak een js bestand voor de server
![image](https://github.com/user-attachments/assets/ee72b4de-6d3f-4a4d-9162-00e0bc9a1cf7)


Maak een nieuw bestand aan package.json
![image](https://github.com/user-attachments/assets/873f0cfb-b3f4-41f8-bfc0-90e8631c3c19)


Maak nu een Docker File aan met dit erin.
![image](https://github.com/user-attachments/assets/1eb46b7e-43f2-4921-bdd8-2391ff07ee2c)


Maak nu een nieuwe naam met deze naam docker-publish.yml 
![image](https://github.com/user-attachments/assets/b2de56a1-3021-4a02-82fb-f7aacf43c18a)

Klik nu een random bestand aan en pas iets kleins aan en commit het 
![image](https://github.com/user-attachments/assets/3af83fcc-b768-4a39-9811-c54216396204)
![image](https://github.com/user-attachments/assets/e6cb3305-353d-4d02-8377-e874b046fd3e)

Na het committen ga je naar actions
![image](https://github.com/user-attachments/assets/794b9f85-66d3-4a85-9cca-78aa80d390da)

In Je action map is je workflow nu normaal aan het runnen dit zie je aan het groene vinkje.
![image](https://github.com/user-attachments/assets/343e7f2d-61e1-4944-aca0-28107a984e6f)












