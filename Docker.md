# Docker
Een vaak voorkomend probleem in de IT sector is wanneer je een applicatie maakt, en deze volledig werkt, maar de moment dat een collega deze probeert te runnen op zijn/haar machine, werkt de applicatie niet, omdat bijvoorbeeld zijn/haar Spring Boot versie anders is dan de jouwe. Om dit probleem tegen de gaan kan je gebruik maken van containers. Het voordeel van containers is dat het framework waar de applicatie op draait mee gepackaged wordt, waardoor er geen nood is om de juiste versie van het framework te installeren.

Docker is een van de software tools die containers ondersteund en waarover deze wiki pagina zal gaan.

<img src="https://cdn.freebiesupply.com/logos/large/2x/docker-logo-png-transparent.png" alt="docker logo" width="200"/>

## Installatie
## Basiscommando's
## Dockerfile
## Docker Compose
Zoals we hebben gezien, is het opzetten en uitvoeren van een Docker-container eenvoudig. In de praktijk zul je echter vaak meerdere containers moeten stoppen, updaten en opnieuw opstarten bij elke wijziging aan de applicatie. Dit kan al snel veel werk opleveren. Om dit te vergemakkelijken, bestaat Docker Compose. Met Docker Compose kun je met een _docker-compose_ bestand snel alle benodigde containers bouwen en opstarten.
### Voorbeeld
Het volgende voorbeeld komt van een Spring Boot applicatie die communiceerd met een PostgreSQL database en een MailHog mail client. De applicatie zelf wordt niet gecontaineriseerd.
```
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
Het uitvoeren van de file kan simpelweg gedaan worden met het volgende commando (zorg dat je in de folder, waar de docker-compose file staat, bent).
```sh
~$ docker-compose up
```


***


# Header1
## Header2
### Header3
#### Header4

**Bold**

_Italic_

`
print("code line")
`

```
print("code block")
System.out.println("code block");
```
* Item 1
* Item 2
1. Item 1
2. Item 2


***


> Blockquote

URL: [localhost](http://localhost)

