# Docker
## inleiding over docker
Docker is een open-source platform dat containerisatie gebruikt om de ontwikkeling, verzending en uitvoering van applicaties te vereenvoudigen. In feite stelt Docker ontwikkelaars in staat om een applicatie met al zijn componenten te verpakken in een eenvoudige container.

Het concept van containers bestaat al sinds de late jaren '70, maar Docker heeft het toegankelijk gemaakt voor een breed publiek van ontwikkelaars. Sinds de lancering in 2013 is Docker uitgegroeid tot een standaard in de industrie, met miljoenen gebruikers wereldwijd, waaronder grote namen als Spotify, PayPal en Uber.

## Waarom wordt docker gebruikt
Docker is een platform dat containers gebruikt om software te verpakken en te draaien. Het zorgt ervoor dat apps overal hetzelfde werken, of je ze nu op je eigen pc draait of in de cloud.
Met Docker maak je een image van je app, inclusief alle benodigdheden. Deze image kun je makkelijk delen en op verschillende systemen draaien. Dat scheelt een hoop gedoe met installaties en compatibiliteit.

## belangrijkste concepten
### Container
Containers zijn eigenlijk kleine, geïsoleerde plaatsen waar software kan worden geïnstalleerd. Ze lijken op mini-virtuele machines, maar zonder het vermogen om een volledig besturingssysteem te hebben.

### Images
De basis van containers is gemaakt van images. Het zijn sjablonen of blauwdrukken waaruit containers worden gemaakt. Alles wat nodig is om een applicatie te laten werken is opgenomen in een image: bibliotheken, systeemtools, runtime en code.

### Dockerfile
Een tekstbestand dat bekend staat als een dockerfile bevat een uitgebreide beschrijving van hoe een image moet worden gebouwd. Het is als een recept voor je containerimage. Hierin geeft u aan welke basisimage u gebruikt, welke commando's u moet uitvoeren en welke bestanden u moet kopiëren.

### Docker Hub
De Docker Hub is de App Store voor Docker-images. Het is een online platform waar je images kunt vinden en delen. Het is nuttig als je niet alles zelf wilt maken of als je je werk wilt delen met collega's of de gemeenschap.

## installatie handleiding

### Docker voor windows 
Begin met een bezoekje aan de officiële windows Docker-site. (https://docs.docker.com/docker-for-windows/install/) Zoek daar naar de download en haal die binnen.

Als je het installatiebestand hebt, start je het op met een dubbele muisklik. Tijdens de installatie krijg je de keuze tussen WSL 2 en Hyper-V. Kies wat het beste bij jouw systeem past.

Vervolgens doorloop je de stappen in het installatieprogramma. Het proces wijst zich grotendeels vanzelf.

Na een succesvolle installatie kun je het programma afsluiten. Docker zou nu klaar moeten zijn voor gebruik op je Windows-machine.

### Docker voor mac-os
Eerst zoek je de Mac-versie van Docker Desktop op. Zoek daar naar de download en haal die binnen. (https://docs.docker.com/desktop/install/mac-install/)

Als je het installatiebestand hebt gedownload, krijg je een .dmg bestand. Klik daar dubbel op om het te openen.

Nu zie je waarschijnlijk een venster met twee icoontjes. Sleep het Docker-icoontje naar je Applications map. Zo kopieer je Docker naar de juiste plek op je systeem.

Om Docker te starten, open je je Applications map en zoek je naar het Docker-icoontje. Met een dubbele klik start je het programma op.

Na deze stappen zou Docker klaar moeten zijn voor gebruik op je Mac. Mogelijk vraagt het systeem nog om bepaalde machtigingen, maar daar word je vanzelf doorheen geleid.


