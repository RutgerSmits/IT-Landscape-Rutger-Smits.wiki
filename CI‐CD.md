CI/CD staat voor Continuous Integration / Continuous Deployment (of Delivery). Het is een samenstelling van twee werkstromen om de bouw en publicatie van een applicatie te automatiseren. CI slaat op de verschillende stappen van de bouw tot en met de integratietesten. CD stelt de applicatie ter beschikking op een hosting service.

Vooral complexe applicaties hebben hier baat bij, omdat zonder extra kost elke nieuwe update snel tot bij de gebruikers geraakt. Er is wel een initiële kost verbonden aan het opzetten van de pijplijn.

GitHub biedt een CI/CD feature aan in de vorm van Github Actions. De gebruiker definieert automatische handelingen in een workflow file.

## The good old days

In het traditionele waterval model van software ontwikkeling bevat de werkstroom van development tot werkende applicatie verscheidene menselijke handelingen en beslissingen.

* De developer legt zijn code voor aan het QA team
* In geval van een succesvolle test geeft het QA team groen licht voor een release
* Als de release klaar is wordt hij door het infrastructuur team op de productieserver geïnstalleerd

In elk van deze stappen kunnen problemen worden vastgesteld, waardoor de cyclus opnieuw moet beginnen. Maar zelfs als er niets fout gaat, kost elke stap nodeloos veel tijd en mankracht. Historisch waren doorlooptijden van meerdere weken geen uitzondering.

CI automatiseert de build, test en release fase. Het schrijven van goede tests met adequate overdekking vertegenwoordigt een belanrgijke initiële kost, maar daarna wordt elke update relatief zeer goedkoop en snel. CD voegt daaraan de deployment naar de productieomgeving toe. Ook hier is een initiële configuratiekost aan verbonden, die al snel terugverdiend wordt.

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

Voor het gebruik van GitHub Actions maken we ook een Dockerfile aan:

```docker
FROM node:18-alpine
WORKDIR /app
COPY . .
RUN yarn install --production
CMD ["node", "src/index.js"]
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

We zijn nu klaar om de workflow file op te bouwen.
In het tabblad Actions bevinden zich templates voor workflows. We kiezen de template voor een Docker Image. Normaal gezien zou deze voorgesteld moeten worden als een van de eerste suggesties. Als dit niet zo is, kun je ernaar zoeken.

![02_CreateAction](https://github.com/user-attachments/assets/4a26e4ac-0b21-40e8-bdaf-5a1c87cbd68b)

Dit maakt een skelet van een workflow-file aan en opent hem in een editor.

![03_EditAction](https://github.com/user-attachments/assets/4e8760d9-3c99-4043-a6db-ae5213be5ff9)

We passen dit aan aan onze behoeften.

```yaml
name: Docker Image CI/CD

on:
  push:
    branches: [ "master" ] # voert de workflow uit telkens wanneer er een push naar de master-branch gedaan wordt

jobs:

  build:
    runs-on: ubuntu-latest # hier draait het build-proces op, niet de applicatie!

    permissions:
      packages: write # om packages te schrijven naar de ghcr

    steps:
    - uses: actions/checkout@v4

    - name: Log in to GitHub Container Registry
      uses: docker/login-action@v3
      with:
        registry: ghcr.io
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }} # het is mogelijk dat je deze token eerst nog moet aanmaken

    - name: Build the Docker image
      run: docker build -t ghcr.io/rutgersmits/voorbeeld-applicatie:latest . # maak een image aan de hand van de Dockerfile
    
    - name: Push the Docker image
      run: docker push ghcr.io/rutgersmits/voorbeeld-applicatie:latest # publiceer de image naar ghcr
```

Als we deze workflow lokaal aanpassen en vervolgens pushen, wordt hij meteen uitgevoerd. Het resultaat zien we in het Actions tabblad.

![04_WorkflowResult](https://github.com/user-attachments/assets/55cee9e0-fc4a-45be-ab52-9444975ab072)

In het Packages tabblad zien we dat onze package gepubliceerd is.

![05_DeployedResult](https://github.com/user-attachments/assets/1abb23b9-37db-493e-8511-de25445d2173)

We kunnen nu lokaal in een commando venster het docker run commando gebruiken om de applicatie te starten vanaf de gepubliceerde image.

```sh
$ docker run -p 3000:3000 ghcr.io/rutgersmits/voorbeeld-applicatie:latest
```

![06_DockerRun](https://github.com/user-attachments/assets/3929f706-5edb-4cce-b212-b1946ba6a2c8)

Tot slot testen we de applicatie in een browser-venster.

![07_WebRun](https://github.com/user-attachments/assets/b039e1b7-a888-4f9c-9b92-8134eb9a719a)
