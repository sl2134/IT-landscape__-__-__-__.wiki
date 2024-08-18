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
Deze docker-compose.yml file zetten we in de wordpress-docker map die we juist aangemaakt hebben.

3. 