Content Management Systemen stellen de gebruiker in staat websites te bouwen en te onderhouden zonder gespecialiseerde IT kennis. Een voorbeeld van zo een CMS is Drupal. Drupal is het CMS waarover deze pagina zal gaan. De reden dat ik liefst Drupal gebruik is omdat het één van de meest populaire CMS is, waardoor er veel bronnen beschikbaar zijn om verdere uitleg te vinden. Ik ga ook gebruik maken van de [officiële Docker image van Drupal](https://hub.docker.com/_/drupal).

De wikipagina gaat ervan uit dat je de pagina over Docker gelezen en begrepen hebt.

# Drupal opstarten
We configureren Drupal met een onderliggende PostgreSQL database. Dat gaat het makkelijkst met een docker-compose file waarin zowel het communicatienetwerk als het data volume gedefinieerd worden. Hier is de yaml file:

```yaml
services:
  postgres:
    image: postgres:latest
    restart: always # herstart de service al hij stopt, tenzij manueel met docker stop
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: drupal
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
    networks:
      - drupal_network
    volumes:
      - pg_data:/var/lib/postgresql/data

  drupal:
    image: drupal:latest
    restart: always # herstart de service al hij stopt, tenzij manueel met docker stop
    ports:
      - "80:80"
    environment:
      DRUPAL_DB_HOST: postgres
      DRUPAL_DB_NAME: drupal
      DRUPAL_DB_USER: user
      DRUPAL_DB_PASSWORD: pass
    depends_on:
      - postgres # enkel uitvoeren als postgres service voltooid is
    networks:
      - drupal_network

volumes:
  pg_data:  # voor data persistentie

networks:
  drupal_network:  # voor interne communicatie tussen drupal en postgres
```

We starten de twee services met het commando ```docker-compose up -d```.

De Drupal interface vraagt nu nog wat configuratie vanaf het [startscherm](http://localhost:80).

In het eerste scherm moeten we alleen maar de interfacetaal kiezen.

![14DrupalTaal](https://github.com/user-attachments/assets/be169062-01ec-4153-8f6a-4957d91f7393)

In het tweede scherm kiezen we voor de standaard installatie.

![15DrupalInstallatie](https://github.com/user-attachments/assets/0829c719-2dd0-4f06-a2b9-69b487a174b9)

In het derde scherm kiezen we als parameters de parameters die we hebben meegegeven in de database service in de compose file. Als Host kiezen we de naam die Docker aan de container gegeven heeft.

![16DrupalDb](https://github.com/user-attachments/assets/71a589ea-7a88-48a0-bbe5-0d367f328db2)

In het vierde scherm creëeren we de nieuwe website.

![17DrupalSiteConfig](https://github.com/user-attachments/assets/632e8e8f-5d41-43a2-af73-02e92139417e)

Na op save and continue te drukken, zal je website voor je klaar staan.