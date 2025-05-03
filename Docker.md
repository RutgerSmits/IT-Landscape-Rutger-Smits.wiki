Een veelvoorkomend probleem in de IT-sector is dat een applicatie volledig werkt op de ene machine, maar niet op die van een collega. Dit kan bijvoorbeeld gebeuren omdat zijn of haar Spring Boot-versie anders is dan de jouwe. Om dit probleem te voorkomen, zijn er onder andere twee mogelijke oplossingen.

Een eerste mogelijkheid is het gebruik van virtuele machines. Bij virtuele machines draait er een volledig besturingssysteem binnen het hoofdbesturingssysteem van je computer. Dus als je applicatie bijvoorbeeld Spring Boot 2 vereist en je computer slechts versie 1 heeft geïnstalleerd, kun je een virtuele machine opzetten met een besturingssysteem waar versie 2 draait. De applicatie zal dan werken binnen die virtuele machine. Virtuele machines hebben echter als nadeel dat ze veel rekenkracht vereisen, aangezien je feitelijk twee besturingssystemen tegelijk draait.

Een andere oplossing is het gebruik van containers.
Het voordeel van containers is dat het framework waarop de applicatie draait, wordt meegeleverd, waardoor het niet nodig is om handmatig de juiste versie van het framework te installeren. Er is bovendien geen apart besturingssysteem nodig, wat betekent dat er minder rekenkracht vereist is.

Docker is een van de softwaretools die containers ondersteunt en waarover deze wikipagina zal gaan.

<img src="https://cdn.freebiesupply.com/logos/large/2x/docker-logo-png-transparent.png" alt="docker logo" width="200"/>

# Installatie
Download de Docker Desktop installer vanaf de [officiële website](https://www.docker.com/). Kies voor de versie die bij jouw besturingssysteem past. In mijn geval is dit Windows AMD64.

![46DockerChooseWisely](https://github.com/user-attachments/assets/7e28eace-10c2-489d-8042-c13ccb612e14)

Bij de installatie zijn er weinig opties om aan- of af te vinken, eigenlijk alleen of je een snelkoppeling wil.

![01DockerInstaller](https://github.com/user-attachments/assets/7f49c865-0e3e-4fc4-914e-16fe2b00a9bd)

Daarna worden alle packages geïnstalleerd en nodigt Docker je uit jezelf aan te melden. Dit is een optionele stap, maar we raden hem wel aan, omdat sommige functies hiervan afhangen.

![05DockerRegister](https://github.com/user-attachments/assets/f35353c3-664b-4321-b62c-15aa6728a3f7)

# Basiscommando's
### Container opstarten
```sh
~$ docker run <image>
```
Het run-commando gaat op zoek naar een image en activeert op basis daarvan een container. Als het gevaagde image niet aanwezig is in de lokale omgeving, wordt het gedownloaded vanaf een configureerbare reeks bronnen.

Zonder parameters neemt dit commando het proces van het commandovenster over. Met de optie -d gaat het proces naar de achtergrond en kun je nieuwe commando's lanceren.

De meeste images willen met de buitenwereld communiceren via één of meer poorten. De optie -p verbindt poortnummers van de container met poortnummers van de host waarop Docker draait.

```sh
~$ docker run -p <hostport>:<containerport> <image>
```

#### Voorbeeld
Het volgende commando lanceert een eenvoudige container met een webserver die de Docker 101 tutorial toont op poort 1234:

```sh
~$ docker run -dp 1234:80 docker/getting-started
```

Als je dit commando voor de eerste keer uitvoert, haalt Docker het image vanaf Docker Hub.

![06DockerRun](https://github.com/user-attachments/assets/d8006c5e-1899-45ab-9184-bee9eafd2ea4)

Daarna kun je de plaatselijke versie van de tutorial vinden op de URL [http://localhost:1234](http://localhost:1234)

### Containers oplijsten
```sh
~$ docker ps
```
Met dit commando kun je de actieve docker containers bekijken. Als je de optie -all bijvoegt, kun je ook de containers die uit staan bekijken. Dit commando is handig om de ids van containers op te zoeken. Die heb je namelijk nodig om de containers te stoppen en opnieuw op te starten.

![07DockerPs](https://github.com/user-attachments/assets/b054e994-120d-4aa0-99e3-69aa29ce9560)

### (Draaiende) containers inspecteren
```sh
~$ docker inspect <container-naam of container-id>
```
Met dit commando kun je docker containers inspecteren. Bij het uitvoeren wordt informatie over de container in JSON-formaat teruggestuurd. In het voorbeeld hieronder is kind_sammet de naam van een ubuntu container.

![45DockerInspect](https://github.com/user-attachments/assets/baa76936-6567-40d4-9222-9aa731edef56)

We zien hier bijvoorbeeld dat de container gestopt is omdat het attribuut "Running" de waarde `false` heeft.

### Image maken
```sh
~$ docker build -t <image-naam> <locatie-van-Dockerfile>
```
Het build commando construeert een nieuwe image aan de hand van een speciaal geformateerde Dockerfile (zie hieronder).

#### Voorbeeld

Het volgende commando gaat ervan uit dat de huidige map een Dockerfile bevat en het hieronder beschreven hello.sh bestand. Het maakt een image aan met de naam hello-rutger.

![08DockerBuild](https://github.com/user-attachments/assets/d10391d4-0f15-425e-a5a5-7acd0ef76797)

Als we het effect van deze container willen zien, moeten we hem starten met het docker run commando, zonder de -d optie te gebruiken (anders gaat de output naar /dev/null).

![09DockerHello](https://github.com/user-attachments/assets/2efd362e-1575-4e56-b92f-50b43c466726)

### Verschillende images combineren
```sh
~$ docker-compose up
```
In praktische toepassingen moeten vaak een groot aantal containers samenwerken. Die samenwerking wordt beschreven in een docker-compose file waarvan het formaat hieronder wordt beschreven. Als de huidige map een file met de naam docker-compose.yaml bevat, dan kunnen de containers gestart worden met het commando docker-compose up en gestopt met docker-compose down. Het up commando heeft ook de -d optie om in de achtergrond te draaien.

![10DockerCompose](https://github.com/user-attachments/assets/ebdc4d99-9cdc-4552-b10f-4ab25c6e762a)

Daarna kun je naar [http://localhost:8025](http://localhost:8025) gaan waarop MailHog draait. Postgres is een beetje moeilijker om te verifiëren, maar als je naar [http://localhost:5432](http://localhost:5432) gaat, krijg je tenminste geen 404 error.

![11MailHog](https://github.com/user-attachments/assets/40120445-84fe-4c83-b211-396741dc0c77)

# Dockerfile
Een Dockerfile is een tekstbestand dat beschrijft hoe een nieuwe image moet worden aangemaakt met het build commando. De meeste Dockerfiles gaan uit van een bestaande image en voegen daar iets aan toe; bijvoorbeeld uitgaande van een Ubuntu image maken we een nieuwe image aan die één bepaald programma in de Ubuntu omgeving laat draaien.

```
FROM ubuntu:latest
WORKDIR /app
COPY hello.sh /app/hello.sh
RUN chmod +x /app/hello.sh
CMD ["/bin/bash", "/app/hello.sh"]
```

* ```FROM ubuntu:latest```

De FROM clausule benoemt de bestaande image waarop onze image gebaseerd zal zijn.

* ```WORKDIR /app```

WORKDIR zet de huidige werkmap voor de daaropvolgende commando's zoals RUN en CMD.

* ```COPY hello.sh /app/hello.sh```

COPY kopieert een bestaand hello.sh bestand naar de omgeving van de image. We hebben een bestand geprepareerd met een eenvoudig shell commando:

```echo "hello Rutger"```

* ```RUN chmod +x /app/hello.sh```

RUN voert een Ubuntu specifiek commando uit tijdens de build, typisch om software te installeren of te configureren. In dit geval maken we ons shell script uitvoerbaar.

* ```CMD ["/bin/bash", "/app/hello.sh"]```

CMD specificeert een commando dat wordt uitgevoerd bij het starten van de container. Zowel RUN als CMD activeren commando's, maar bij RUN is dit een onderdeel van het bouwen van een image (éénmalig en permanent), terwijl dit bij CMD elke keer opnieuw wordt uitgevoerd en geen permanente verandering van het image veroorzaakt.

# Docker Compose
Zoals we hebben gezien, is het opzetten en uitvoeren van een Docker-container eenvoudig. In de praktijk zul je echter vaak meerdere containers moeten stoppen, updaten en opnieuw opstarten bij elke wijziging aan de applicatie. Dit kan al snel veel werk opleveren. Om dit te vergemakkelijken, bestaat Docker Compose. Met Docker Compose kun je met een _docker-compose_ bestand snel alle benodigde containers bouwen en opstarten.
## Voorbeeld
Het volgende voorbeeld komt van een Spring Boot applicatie die communiceert met een PostgreSQL database en een MailHog mail client. De applicatie zelf wordt niet gecontaineriseerd.
```yaml
services:
  database:
    profiles:
      - prod
    image: 'postgres:16'
    ports:
      - '5432:5432'
    environment:
      - 'POSTGRES_USER=admin'
      - 'POSTGRES_DB=foodDelivery'
      - 'POSTGRES_PASSWORD=password'

  mailhog:
    image: mailhog/mailhog:latest
    ports:
      - '1025:1025'
      - '8025:8025'
```
Er worden twee services gedefinieerd: __database__ en __mailhog__.
### Database
* ```profiles: - prod```

De database wordt alleen gebruikt wanneer het profiel 'prod' actief is. Dit is minder relevant voor deze tutorial.
* ```image: 'postgres:16'```

De officiële image van PostgreSQL 16 wordt gebruikt. Als deze nog niet gedownload is, gebeurt dit automatisch bij het uitvoeren van het bestand.

* ```ports: - '5432:5432'```

Poort 5432 van de host wordt doorgestuurd naar poort 5432 van de container. Dit is belangrijk, zodat andere containers of applicaties weten hoe ze met de database kunnen communiceren.

* ```environment: POSTGRES_USER=admin```, ```environment: POSTGRES_DB=foodDelivery```, ```environment: POSTGRES_PASSWORD=password```

Dit zijn omgevingsvariabelen die worden gebruikt om de database te configureren. De naam van de beheerder (admin) is '__admin__', de naam van de database is '__foodDelivery__', en het wachtwoord van de beheerder om toegang te krijgen tot de database is '__password__'.

### Mailhog

* ```image: mailhog/mailhog:latest```

De officiële en meest recente image van MailHog wordt gebruikt. Ook hier geldt dat als deze nog niet is gedownload, dit automatisch gebeurt bij het uitvoeren van het bestand.

* ```ports: - '1025:1025'```, ```ports: - '8025:8025'```

Net als bij de database leggen deze commando's een koppeling (mapping) vast tussen de interne poorten van de container en de poorten van de host.

Het uitvoeren van het bestand kan eenvoudig worden gedaan met het volgende commando (zorg ervoor dat je in de map staat waar het docker-compose bestand zich bevindt).
```sh
~$ docker-compose up
```