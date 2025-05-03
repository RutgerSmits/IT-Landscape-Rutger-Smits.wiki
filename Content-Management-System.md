Content Management Systemen stellen de gebruiker in staat websites te bouwen en te onderhouden zonder gespecialiseerde IT kennis. De organisatie van pagina's en onderdelen, het beheer van toegangsrechten en de techniciteit van HTML, CSS en JavaScript worden allemaal afgeschermd door een grafische gebruikersinterface.

De meest voorkomende functies van CMS-en zijn:
* beheer van gebruikers en rollen
* organisatie van content (assets) in verzamelingen of repositories
* samenwerking en versiebeheer

Een voorbeeld van zo een CMS is Drupal. Drupal is het CMS waarover deze pagina zal gaan. De reden dat ik liefst Drupal gebruik is omdat het één van de meest populaire CMS is, waardoor er veel bronnen beschikbaar zijn om verdere uitleg te vinden. Ik ga ook gebruik maken van de [officiële Docker image van Drupal](https://hub.docker.com/_/drupal).

![44DrupalLogo](https://github.com/user-attachments/assets/0efa2599-cd31-4e61-bd25-74ef2f26645b)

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

Na op save and continue te drukken, zal het skelet van je website voor je klaar staan.

# Pagina aanmaken
Als voorbeeld gaan we een pagina aanmaken met ons CV erop.

Linksboven zit de knop content om pagina's aan te maken en te beheren.

![18CV01](https://github.com/user-attachments/assets/6ac7a4bc-c860-4a09-8d1c-fd48205a4fe4)

In het begin is de lijst van pagina's leeg. Klik op Add content om een nieuwe pagina aan te maken.

![19CV02](https://github.com/user-attachments/assets/9a7b5517-9d33-4e56-9f19-197fc3a65122)

Kies voor basic page.

![20CV03](https://github.com/user-attachments/assets/fa3e12c2-cbaa-4182-82f4-faced98ef9ef)

Nu komen we in de eigenlijke editor. In het gedeelte 'body' is er de keuze tussen drie graden van complexiteit voor wat betreft de mogelijkheden tot editing. Het is ook mogelijk rechtstreeks in html te coderen. Afbeeldingen kunnen geuploaded worden of rechtstreeks geplakt in de editor.

![22CVEditing](https://github.com/user-attachments/assets/f4eecbc6-2979-4089-b707-ba8d239020f9)

Bij het bewaren, is er een optionele setting 'published'. Een pagina die nog niet gepubliceerd is, is alleen toegankelijk voor beheerders van de website.

De pagina is nu bewaard, al dan niet gepubliceerd met een genummerd adres zoals localhost/node/2. We kunnen de pagina ook associëren met een betekenisvolle padnaam zoals localhost/aboutme. Daarvoor bevindt zich rechts in het bewerkingsvenster het veld URL-alias.

![24CVAlias](https://github.com/user-attachments/assets/e3fdecf9-5e3d-4447-b9df-c32b48becf9c)

De pagina is nu toegankelijk via de URL [http://localhost:80/aboutme](http://localhost:80/aboutme).

![25CVUpdated](https://github.com/user-attachments/assets/9077ae20-1534-4f97-801f-2e5162d37f0d)

Je kunt ook de pagina promoveren tot hoofdpagina door naar content te gaan en hierbij 'Promote to front page' te kiezen'.

![25CVPromotion](https://github.com/user-attachments/assets/1e117b4c-6332-499b-ad72-a2d0213138c4)

### Finaal resultaat
We vervolledigen nu de pagina en publiceren het resultaat.

![26CVResult](https://github.com/user-attachments/assets/49e6e694-4f64-43a5-bf33-e1fc82f585df)
