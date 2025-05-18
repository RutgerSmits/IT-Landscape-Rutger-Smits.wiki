CI/CD staat voor Continuous Integration / Continuous Deployment (of Delivery). Het is een samenstelling van twee werkstromen om de bouw en publicatie van een applicatie te automatiseren. CI slaat op de verschillende stappen van de bouw tot en met de integratietesten. CD stelt de applicatie ter beschikking op een hosting service.

Vooral complexe applicaties hebben hier baat bij, omdat zonder extra kost elke nieuwe update snel tot bij de gebruikers geraakt. Er is wel een initiële kost verbonden aan het opzetten van de pijplijn.

GitHub biedt een CI/CD feature aan in de vorm van Github Actions. De gebruiker definieert automatische handelingen in een workflow file.

# Voorbeeld met GitHub Actions

Als voorbeeld nemen we de voorgemaakte applicatie van de docker tutorial op: [https://docs.docker.com/get-started/workshop/02_our_app/](https://docs.docker.com/get-started/workshop/02_our_app/).

Dit is een node-webapplicatie die luistert op poort 3000. We verpakken de applicatie in een Docker-image gebasseerd op node. Vervolgens publiceren we de image naar de GitHub Container Registry (GHCR). Het geheel wordt beschreven in de volgende compose-file:

```yaml
services:
  app:
    image: node:18-alpine
    command: sh -c "yarn install && yarn run dev"
    ports:
      - 3000:3000
    working_dir: /app
    volumes:
      - ./:/app
    environment:
      MYSQL_HOST: mysql
      MYSQL_USER: root
      MYSQL_PASSWORD: secret
      MYSQL_DB: todos
  
  mysql:
    image: mysql:8.0
    volumes:
      - todo-mysql-data:/var/lib/mysql
    environment:
      MYSQL_ROOT_PASSWORD: secret
      MYSQL_DATABASE: todos
    
volumes:
  todo-mysql-data:
```

We vertrekken van een kopie van de bronbestanden op onze lokale machine en we voegen hier een .gitignore bestand aan toe. Ik vul deze aan met de volgende template: [https://github.com/github/gitignore/blob/main/Node.gitignore](https://github.com/github/gitignore/blob/main/Node.gitignore) om de volumineuze bibliotheken van node uit de repository weg te houden.

Met de volgende commando's pushen we de projectbestanden naar de repository:
```sh
$ git init
$ git remote add origin <jouw-repo-URL.git>
$ git add .
$ git commit -m "initial commit"
$ git push -u origin master
```

Als je dan je GitHub repo ververst zou je het ongeveer volgende moeten zien:

![01_InitialGitHub](https://github.com/user-attachments/assets/c735925c-2689-421d-8052-a4d2979455c1)

De Docker-gerelateerde bestanden Dockerfile en docker-compose.yaml zullen nog niet aanwezig zijn. We zijn nu klaar om de workflow file op te bouwen.