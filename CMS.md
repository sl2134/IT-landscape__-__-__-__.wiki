# CMS
![](https://blog.hubspot.com/hs-fs/hubfs/Image%20Pack-CMS%20-72-png.webp?width=650&height=394&name=Image%20Pack-CMS%20-72-png.webp)
## Wat is CMS
Een Content Management Systeem (CMS) is een software dat het bouwen en onderhouden van websites vereenvoudigt. Het stelt gebruikers in staat om een website te creëren, bewerken en beheren zonder veel technische kennis.

Kernpunten van een CMS zijn:

1. Gebruiksvriendelijke interface voor het beheer
2. Splitsing van inhoud en ontwerp
3. Mogelijkheid tot samenwerking tussen meerdere gebruikers
4. Uitbreidbaar met plugins en thema's

CMS-platforms bieden vaak een brede optie aan functies, van eenvoudige websites tot complexere websites. Ze zijn ontworpen om zowel beginners als ervaren webdesigners te ondersteunen bij het efficiënt beheren van online content.

## Mijn gekozen CMS (WordPress)
Ik heb gekozen voor WordPress omdat ik er ervaring al mee heb. Ik vind persoonlijk dat het zeer gebruiksvriendelijk, flexibel en open source is. hierdoor raad ik het ook vaak aan bij mensen die graag hun eerste website willen proberen maken zonder dat ze veel kennis erover moeten hebben.

## Korte uitleg en belangrijke concepten over WordPress
WordPress is een populair contentmanagementsysteem dat in 2003 werd gelanceerd. Het begon als een platform voor blogs, maar is uitgegroeid tot een veelzijdig systeem waarmee je allerlei soorten websites kunt bouwen.

De kracht van WordPress zit in de combinatie van eenvoudigheid en flexibiliteit. Je kunt snel aan de slag met kant-en-klare thema's (WYSIWYG "What You See Is What You Get"), maar ook maatwerk leveren met eigen code (code editor). Het systeem draait op PHP en MySQL.

Veel websitebeheerders kiezen WordPress vanwege de gebruiksvriendelijke interface en de grote community. Er zijn zeer veel gratis en betaalde thema's en plugins beschikbaar, waardoor je de functionaliteit van je site makkelijk kunt uitbreiden.

Leuk weetje :WordPress wordt gebruikt door zo'n 40% van alle websites wereldwijd, van kleine websites tot grote nieuwssites. Een aantal grote websites die Wordpress gebruiken zijn: The New Yorker, BBC, Time Magazine en Vogue.

## Opstart-instructies 
1. Maak een nieuwe directory aan voor het project. we noemen het wordpress-docker 
Dit gaan we doen via de terminal.
```
mkdir wordpress-docker
```
eens de map aangemaakt is gaan we change directory (map veranderen) doen naar de wordpress-docker map.
```
cd wordpress-docker
```

<img width="565" alt="Screenshot 2024-08-18 at 17 37 37" src="https://github.com/user-attachments/assets/2086b7d9-6c33-4e80-aea6-7933376ad239">

2. vervolgens maken we een docker-compose.yml file aan met deze inhoud erin.

```ruby
version: '3'

services:
  db:
    image: mysql:8.0
    volumes:
      - db_data:/var/lib/mysql
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: somewordpress
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: wordpress
    platform: linux/arm64/v8

  wordpress:
    depends_on:
      - db
    image: wordpress:latest
    ports:
      - "8000:80"
    restart: always
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: wordpress
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - wordpress_data:/var/www/html
    platform: linux/arm64/v8

volumes:
  db_data:
  wordpress_data:
```
Deze docker-compose.yml file zetten we in de wordpress-docker map die we juist aangemaakt hebben. ( let op: deze lijn code platform: linux/arm64/v8 heb ik gebruikt omdat ik met een m2 toestel werk als u windows gebruikt mag u dit weghalen uit de code. zoals hieronder getoond) 

```ruby
version: '3'

services:
  db:
    image: mysql:5.7
    volumes:
      - db_data:/var/lib/mysql
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: somewordpress
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: wordpress

  wordpress:
    depends_on:
      - db
    image: wordpress:latest
    ports:
      - "8000:80"
    restart: always
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: wordpress
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - wordpress_data:/var/www/html

volumes:
  db_data:
  wordpress_data:
```

3. start nu de containers op met de volgende code in de terminal. dit zal de nodige images pullen en de server opstarten.
```
docker-compose up -d 
```
<img width="565" alt="Screenshot 2024-08-18 at 17 45 02" src="https://github.com/user-attachments/assets/57443f90-d3f3-45bf-b082-d297db7eff2a">

Wacht nu even tot alles is opgestart en voor dit te controleren kan u deze code gebruiken 

```
docker-compose ps
```
<img width="1048" alt="Screenshot 2024-08-18 at 17 46 28" src="https://github.com/user-attachments/assets/d7a184c9-35bc-4b8d-be8c-ceed8541f58d">

Als de status Up is is alles correct geladen.

## Jouw CV pagina maken.

1. Nu alles opgestart en klaarstaat kan u naar de WordPress gaan door de volgende link in je browser te zetten (http://localhost:8000). Eens u dit gedaan hebt zal u deze pagina voor u zien en mag u uw taal kiezen en op volgende klikken.
<img width="1710" alt="Screenshot 2024-08-18 at 17 47 34" src="https://github.com/user-attachments/assets/c0007df6-d6f7-48cf-9a72-52f67f2b9407">


2. Nu zal wordpress installatie volgen. Er wordt gevraagd om wat informatie in te geven zoals u de titel van uw website (hier vult u de titel in dat u wilt dat u website noemt), uw gebruikersnaam (kies een gebruikersnaam die u wilt gebruiken voor de login), uw paswoord (kies een sterk wachtwoord) en uw e-mail adres (zorg dat deze zeker correct is en kijk het dubbel na). vervolgens klik je op installeer WordPress als al gegevens correct zijn.
<img width="1710" alt="Screenshot 2024-08-18 at 17 51 08" src="https://github.com/user-attachments/assets/c24c0256-f0aa-4a39-b281-690db61baf80">


3. Nu zal u een scherm ziet dat uw WordPress geïnstalleerd is. klik nu op login.
<img width="797" alt="Screenshot 2024-08-18 at 17 51 49" src="https://github.com/user-attachments/assets/19d3002d-a2cc-496b-81dd-8e59ee517520">


4. Er zal nu gevraagd worden voor u in te loggen. Geef je gebruikersnaam of email in en je wachtwoord en klik op login.
<img width="797" alt="Screenshot 2024-08-18 at 17 52 04" src="https://github.com/user-attachments/assets/bc45a8ef-8333-4101-b490-6a2fb23df22c">

5. Nu je bent ingelogd zie je het dashboard van Wordpress. Dit is het begin voor jou eerste website te maken.
<img width="1710" alt="Screenshot 2024-08-18 at 17 53 02" src="https://github.com/user-attachments/assets/f62e452c-634d-4506-b975-0503563f4844">

6. Voor een nieuwe pagina te maken klikt u op pages links van het scherm. en vervolgens links vanboven op add new page klikken om de nieuwe pagina aan te maken.
<img width="1710" alt="Screenshot 2024-08-18 at 17 53 41" src="https://github.com/user-attachments/assets/6f5094bd-a1a5-4a91-8935-09abe8adc410">

7. Nu zie je het begin van je hoofdpagina. 
<img width="1710" alt="Screenshot 2024-08-18 at 17 54 43" src="https://github.com/user-attachments/assets/bddbe233-f575-48bd-8b9f-7747d16d7c9c">

8. Voor onze cv te maken zullen we als titel Mijn CV gebruiken. Verder zal je dan je info invullen er onder en probeer wat de experimenteren met fotos en fonds.
<img width="1710" alt="Screenshot 2024-08-18 at 18 12 21" src="https://github.com/user-attachments/assets/2b760cdf-6b62-4a4f-8a11-d324a73b1764">

9. eens je website af is kan je rechts vanboven op publish klikken en je website bezichtigen door erna op je link te klikken rechts in het midden van je scherm 
<img width="404" alt="Screenshot 2024-08-18 at 19 16 14" src="https://github.com/user-attachments/assets/564f2be3-d8fa-4b82-bfcd-fec9d6ddd6fa">
<img width="1693" alt="Screenshot 2024-08-18 at 19 16 38" src="https://github.com/user-attachments/assets/26188271-9d4a-47dd-b347-9112b842bff7">

10. nu je al deze stappen hebt gevolgd kan je een wordpress website maken met een docker compose. Veel succes met je volgende sites, ik wens je het beste!!






