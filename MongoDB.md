# Wat is MongoDB?
MongoDB is een open-source database die anders werkt dan de traditionele databases die we al jaren kennen. Het valt onder de categorie 'NoSQL', wat eigenlijk betekent dat het niet de standaard SQL-aanpak volgt.

Een van de grote pluspunten van MongoDB is hoe goed het kan omgaan met groei. Als je project groter wordt dan groeit MongoDB makkelijk mee. Het is ook zeer flexibel in gebruik.

In plaats van data in tabellen te stoppen zoals oude databases doen. Gebruikt MongoDB een systeem dat lijkt op JSON-documenten. Dat klinkt ingewikkelder, maar het komt erop neer dat je makkelijker kunt werken met gegevens die niet altijd dezelfde structuur hebben.

MongoDB is gebouwd om grote hoeveelheden data aan te kunnen. Dat maakt het handig voor projecten die snel groeien of veel verschillende soorten informatie moeten opslaan.

Voor programmeurs is MongoDB vaak makkelijker werken. Het sluit beter aan bij hoe zij denken over data, wat het schrijven van code vaak wat natuurlijker en sneller maakt.


## stappenplan voor het opstarten van MongoDB

1. Maak een nieuwe directory aan voor het project. we noemen het mijn-mongodb-project. 
Dit gaan we doen via de terminal.
```
mkdir mijn-mongodb-project
```
eens de map aangemaakt is gaan we change directory (map veranderen) doen naar de mijn-mongodb-project map.
```
cd mijn-mongodb-project

```

<img width="565" alt="Screenshot 2024-08-18 at 20 07 07" src="https://github.com/user-attachments/assets/bcce781c-c3ee-4f18-8af3-3630b7581bc0">

2. vervolgens maken we een docker-compose.yml file aan met deze inhoud erin.

```ruby
version: '3.8'

services:
  mongodb:
    image: arm64v8/mongo:latest
    container_name: mijn-mongodb
    restart: always
    ports:
      - "27017:27017"
    volumes:
      - mongodb_data:/data/db
    environment:
      MONGO_INITDB_ROOT_USERNAME: root
      MONGO_INITDB_ROOT_PASSWORD: voorbeeld_wachtwoord
    platform: linux/arm64/v8
    command: mongod --bind_ip_all

  mongo-express:
    image: mongo-express
    restart: always
    ports:
      - "8081:8081"
    environment:
      ME_CONFIG_MONGODB_ADMINUSERNAME: root
      ME_CONFIG_MONGODB_ADMINPASSWORD: voorbeeld_wachtwoord
      ME_CONFIG_MONGODB_URL: mongodb://root:voorbeeld_wachtwoord@mongodb:27017/

volumes:
  mongodb_data:
```

Deze docker-compose.yml file zetten we in de mijn-mongodb-project map die we juist aangemaakt hebben. ( let op: deze lijn code platform: linux/arm64/v8 heb ik gebruikt omdat ik met een m2 toestel werk als u windows gebruikt mag u dit weghalen uit de code. zoals hieronder getoond) 

```ruby
version: '3.8'

services:
  mongodb:
    image: arm64v8/mongo:latest
    container_name: mijn-mongodb
    restart: always
    ports:
      - "27017:27017"
    volumes:
      - mongodb_data:/data/db
    environment:
      MONGO_INITDB_ROOT_USERNAME: root
      MONGO_INITDB_ROOT_PASSWORD: voorbeeld_wachtwoord
    command: mongod --bind_ip_all

  mongo-express:
    image: mongo-express
    restart: always
    ports:
      - "8081:8081"
    environment:
      ME_CONFIG_MONGODB_ADMINUSERNAME: root
      ME_CONFIG_MONGODB_ADMINPASSWORD: voorbeeld_wachtwoord
      ME_CONFIG_MONGODB_URL: mongodb://root:voorbeeld_wachtwoord@mongodb:27017/

volumes:
  mongodb_data:
```
3. start nu de containers op met de volgende code in de terminal. dit zal de nodige images pullen en de server opstarten.
```
docker-compose up -d 
```
<img width="565" alt="Screenshot 2024-08-18 at 20 15 13" src="https://github.com/user-attachments/assets/d4d9a42c-e4af-4e6c-8da8-c78ff75757b1">

Wacht nu even tot alles is opgestart en voor dit te controleren kan u deze code gebruiken 

```
docker-compose ps
```

<img width="908" alt="Screenshot 2024-08-18 at 20 24 06" src="https://github.com/user-attachments/assets/72eb8da0-cde3-45ba-9a77-a6bb767ee98c">

## Jouw MongoDB beheren.

1. Nu alles opgestart en klaarstaat kan u naar de MongoDB gaan door de volgende link in je browser te zetten (http://localhost:8081). Eens u dit gedaan hebt zal u deze pagina voor u zien.
<img width="1710" alt="Screenshot 2024-08-18 at 20 44 51" src="https://github.com/user-attachments/assets/b2333943-c645-4e97-a687-7271882ddbfc">

2. voor een databank aan te maken vult u hier een naam in en klikt u op: create database.
<img width="1229" alt="Screenshot 2024-08-18 at 20 46 04" src="https://github.com/user-attachments/assets/b61b71db-f681-4584-9d9e-0fa2cfaecd58">

3. als u op view klikt krijgt u de opties voor collecties te exporteren, als json te downloaden of te importeren. u kan ook een collectie toevoegen door een naam in te geven en op de knop create collection te klikken. 
<img width="1229" alt="Screenshot 2024-08-18 at 20 52 19" src="https://github.com/user-attachments/assets/a68af113-6b03-4886-b5d9-5728a6070b39">

4. als u een document wilt toevoegen doet u dat via de new document knop en vult u de JSON code in en klikt u op save.
<img width="1229" alt="Screenshot 2024-08-18 at 20 57 31" src="https://github.com/user-attachments/assets/29fe8462-1831-428f-9c58-48e7a4dcffad">

5. zoals u ziet is het document succesvol toegevoegd en staat het in de databank.
<img width="1229" alt="Screenshot 2024-08-18 at 21 01 52" src="https://github.com/user-attachments/assets/1ee8ddea-b0d9-446b-93d9-11d98d7e206c">
