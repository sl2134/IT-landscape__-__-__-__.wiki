# wat is CI/CD

CI/CD is een aanpak in softwareontwikkeling die veel bedrijven tegenwoordig gebruiken. Het staat voor Continuous Integration en Continuous Deployment (of Delivery). In essentie gaat het erom het maken, testen en uitbrengen van software te versoepelen en zoveel mogelijk te automatiseren.

- Continuous Integration (CI) betekent dat ontwikkelaars hun code vaak - meestal dagelijks - samenvoegen in één centrale plek. Elke keer als dit gebeurt, worden er automatisch tests gedraaid. Zo merk je problemen vroeg.

- Continuous Deployment (CD) gaat nog een stap verder. Hierbij wordt code die alle tests heeft doorstaan meteen online gezet. Waardoor direct automatisch de nieuwste versie online staat.

- Bij Continuous Delivery (ook CD) zit er nog wel een menselijke controle tussen. Iemand moet op de knop drukken om de nieuwe code echt in productie te brengen.
Waarom doen zoveel bedrijven dit?

1. Je kunt sneller nieuwe dingen uitbrengen
2. De kwaliteit van je software gaat omhoog
3. Er is minder kans op menselijke fouten
4. programmeurs kunnen efficiënter werken

Door CI/CD in te zetten, maken bedrijven hun softwareontwikkeling een stuk vlotter. 

## Docker image maken 
1. we beginnen met de getting-started-app repository te clonen met deze commando:
```
 git clone https://github.com/docker/getting-started-app.git
```

<img width="566" alt="Screenshot 2024-08-18 at 22 34 01" src="https://github.com/user-attachments/assets/52d09f06-ecb1-4955-9f84-df3066c8002b">

2. vervolgens zorgen we dat we in de juiste directory zitten door deze commando te gebruiken.
```
cd getting-started-app
```


<img width="566" alt="Screenshot 2024-08-18 at 22 40 03" src="https://github.com/user-attachments/assets/8f6a079e-b041-42ed-963e-6458330927a4">

3. Nu maken we een dockerfile aan met deze commando 
```
touch Dockerfile
```

<img width="566" alt="Screenshot 2024-08-18 at 22 41 34" src="https://github.com/user-attachments/assets/5e67f894-ef65-4d33-a1a5-6b9684dd8242">

4. gebruik vervolgens een tekst editor of een code editor om deze inhoud in de dockerfile te zetten.
```ruby
# syntax=docker/dockerfile:1

FROM node:18-alpine
WORKDIR /app
COPY . .
RUN yarn install --production
CMD ["node", "src/index.js"]
EXPOSE 3000
```

5. bouw vervolgens de image met deze commando.
```
docker build -t getting-started .
```

<img width="566" alt="Screenshot 2024-08-18 at 22 48 36" src="https://github.com/user-attachments/assets/2645ea17-5829-4cab-8812-ef4a4dd3046f">

## De image starten

1. om de container te laten starten gebruiken we de volgende commando.

```
docker run -dp 127.0.0.1:3000:3000 getting-started
```

<img width="665" alt="Screenshot 2024-08-18 at 22 54 37" src="https://github.com/user-attachments/assets/a97e2f9f-00aa-4a77-ba52-bb18f2285357">

2. vervolgens ga je naar je browser en voer je de link (http://localhost:3000) in en zie je dat de basic app online staat.

<img width="830" alt="Screenshot 2024-08-18 at 22 56 59" src="https://github.com/user-attachments/assets/d14dd1be-e879-4a3f-a700-955ce23ab0d9">

3. Test door wat items toe te voegen om te zien of ze van de front end naar de backend gaan. Als je de items ziet toegevoegd worden werkt het perefect.
<img width="830" alt="Screenshot 2024-08-18 at 22 58 20" src="https://github.com/user-attachments/assets/e40e2343-3c7b-4828-a4fe-031579f2a3b2">

## Image automatisch te pushen naar de Package Registry op Github.

1. we maken een .github directory aan en we maken een subdirectory genaamd workflows met de volgende commando.
```
mkdir -p .github/workflows
```

<img width="718" alt="Screenshot 2024-08-18 at 23 24 45" src="https://github.com/user-attachments/assets/5c7695ed-8420-41fc-bfd9-89d5f8fca0f5">
