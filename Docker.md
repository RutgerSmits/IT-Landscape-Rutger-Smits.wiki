# Docker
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

