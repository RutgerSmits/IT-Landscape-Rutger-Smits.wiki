Content Management Systemen stellen de gebruiker in staat websites te bouwen en te onderhouden zonder gespecialiseerde IT kennis. Een voorbeeld van zo een CMS is Drupal. Drupal is het CMS waarover deze pagina zal gaan. De reden dat ik liefst Drupal gebruik is omdat het één van de meest populaire CMS is, waardoor er veel bronnen beschikbaar zijn om verdere uitleg te vinden. Ik ga ook gebruik maken van de [officiële Docker image van Drupal](https://hub.docker.com/_/drupal).

De wikipagina gaat ervan uit dat je de pagina over Docker gelezen en begrepen hebt.

# Drupal opstarten
Installeer Docker Desktop als je dat nog niet gedaan hebt.
Open een commandovenster en typ het volgende:
```sh
~$ docker run -dp 80:80 drupal
```
![12DrupalRun](https://github.com/user-attachments/assets/5122eff2-3799-4957-808e-582edee02c02)

Drupal heeft een aparte database container nodig. In hetzelfde commandovenster typ het volgende:
```sh
~$ docker run -dp 5432:5432 -e POSTGRES_DB=drupal -e POSTGRES_USER=user -e POSTGRES_PASSWORD=pass postgres:15
```
![13PostgresRun](https://github.com/user-attachments/assets/9a42471e-b670-4f16-a098-74e638cf8ed3)

Surf naar [http://localhost:80](http://localhost:80).

Kies je favoriete taal en ga verder.

Kies het standaard installatie profiel en ga verder.

![14InstallatieProfiel](https://github.com/user-attachments/assets/9c795d4d-d465-4b08-9372-f78e4fe3892b)

Kies voor een PostgreSQL database en vul de parameters in (password is pass in mijn voorbeeld). Verifieer in de advanced options dat de host die je gekozen heb bij het runnen van de container van de database dezelfde is (localhost:5432 in mijn voorbeeld).

![15InstallatieDb](https://github.com/user-attachments/assets/ad416bc1-b244-4cab-945b-99024e7617e1)
