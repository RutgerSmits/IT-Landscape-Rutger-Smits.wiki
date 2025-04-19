Een NoSQL database is een database waarbij er weinig tot geen SQL een rol speelt in het queryen. Er zijn verschillende soorten NoSQL databases, waaronder key-value databases, column-oriented databases, document-based databases en graph databases.

De voordelen van NoSQL databases liggen in hun flexibele schema's, schaalbaarheid en performantie.

In deze wiki zal de focus gelegd worden op één bepaalde databank MongoDB. MongoDB is een document-based database.

Een MongoDB-database is niet opgebouwd uit tabellen, zoals bij een relationele database, maar uit collecties van documenten. Een collectie speelt de rol van een tabel, waarbij de afzonderlijke documenten als records fungeren. Op het laagste niveau is een document een JSON-datastructuur. Een typisch document is een verzameling key-valueparen. De keys kunnen worden geïnterpreteerd zoals de kolommen van een relationele tabel.

```
{
    _id: ObjectId('68038c32249a5e2d38905fd9'),
    name: 'groen',
    hex: '00FF00'
}
```

Dit model maakt MongoDB _horizontaal schaalbaar:_ een NoSQL database kan gemakkelijk verdeeld worden over verscheidene servers. Het is ook _flexibel_ omdat de documenten binnen één collectie niet allemaal dezelfde keys moeten hebben, zoals bij de kolommen van een relationele tabel. De _performantiewinst_ uit zich vooral bij leesoperaties door duplicatie of embedding van verwante gegevens.

### Toepassingen

MongoDB en andere NoSQL-systemen kunnen in principe overal worden toegepast waar een relationele database normaal gesproken de persistentielaag verzorgt. Hun voordeel komt vooral tot uiting in situaties waarin het datamodel snel kan veranderen. Voorbeelden hiervan zijn: webapplicaties waarbij gebruikersprofielen variabele velden bevatten, webshops met uiteenlopende producteigenschappen, en machine learning-toepassingen met grote hoeveelheden semi-gestructureerde data.

# MongoDB opstarten

We configureren MongoDB met de nodige beheersoftware Mongo Express. We maken hierbij ook een volume aan om de data te persisteren. Hier is een Docker-compose file om de twee tools samen te configureren.

```yaml
services:
  mongo:
    image: mongo:latest
    container_name: mongodb
    restart: always
    ports:
      - "27017:27017"
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: pass
    volumes:
      - mongo_data:/data/db

  mongo-express:
    image: mongo-express:latest
    container_name: mongo_express
    restart: always
    ports:
      - "8081:8081"
    depends_on:
      - mongo
    environment:
      ME_CONFIG_MONGODB_ADMINUSERNAME: admin
      ME_CONFIG_MONGODB_ADMINPASSWORD: pass
      ME_CONFIG_MONGODB_SERVER: mongo

volumes:
  mongo_data:
```

De eigenlijke database krijgt als container naam mongodb en luistert naar poort 27017 op localhost.

De tweede container heet vanzelfsprekend mongo_express en kan via een browser geraadpleegd worden op [http://localhost:8081](http://localhost:8081).

Na het inloggen als admin krijgen we het volgende overzichtscherm:

![27MongoDBHome](https://github.com/user-attachments/assets/c4d53b78-2c5e-43d9-978e-e54e5429f935)

# Gebruik van MongoDB via de command line

Om in een terminal op onze plaatselijke computer in te loggen bij mongodb voeren we het commando mongosh in bij de shell van de Docker container.
```sh
docker exec -it mongodb mongosh --username=admin --password=pass
```
We krijgen nu de specifieke prompt van mongodb.

![28MongoShPrompt](https://github.com/user-attachments/assets/13664fb9-4b84-48bd-87fe-cfca5c154c7c)

We kunnen nu rechtstreeks interageren met de mongodb container. De volgende commando's creëren een document in een collectie in een database. Omdat de collectie en de database nog niet bestaan, worden ze automatisch aangemaakt.

![29MongoCreate](https://github.com/user-attachments/assets/3950404e-f560-4bbb-9859-61b8e77baafa)

Het commando use magweg creëert op zich nog geen database: dat gebeurt pas wanneer we een collectie en document toevoegen. Het resultaat kunnen we bekijken in Mongo Express.

![30MongoExpressResult](https://github.com/user-attachments/assets/fdae9fa4-5dba-4da1-88b7-aa0cfb230bf7)

# Backup maken en herstellen
### Backup maken

Het commando om een backup te maken is mongodump. Het volgende Docker commando creëert een backup van alle databases behalve config en local.

```sh
docker exec mongodb mongodump --username=admin --password=pass --authenticationDatabase=admin --out=/data/backup
```

We kopiëren het resultaat van een folder binnen de Docker container naar een folder van het lokale filesysteem.
```sh
docker cp mongodb:/data/backup ./backup
```

![31BackupCLI](https://github.com/user-attachments/assets/d15eae55-c42a-4d44-a485-06e435f00b6d)

Mongo schrijft de informatie in json formaat naar één subfolder per database. Dat de backup succesvol is, zien we in de explorer.

![32BackupExplorer](https://github.com/user-attachments/assets/7d1f2dc0-73b7-4dd1-83d0-cdc15a74f5e6)

### Backup herstellen

We gaan nu uittesten of de backup succesvol was door de magweg database te verwijderen en dan te herstellen via de backup.
Verwijder als eerste de magweg database via de Mongo Express interface.

De restore bestaat net als de backup uit twee stappen, maar dan in de omgekeerde volgorde. Eerst kopiëren we de backup bestanden van het lokale filesysteem naar het filesysteem van de container.

```sh
docker cp ./backup mongodb:/data/
```

Daarna herstellen we de database met het mongorestore commando.

```sh
docker exec mongodb mongorestore --username=admin --password=pass --authenticationDatabase=admin /data/backup
```

![33RestoreCLI](https://github.com/user-attachments/assets/2d9e2070-7d46-459a-9fe2-878ba11a510d)

We kunnen het effect verifiëren door de webpagina van Mongo Express te verversen (de database magweg verschijnt opnieuw) en daarna naar ons enige document te navigeren.

![34RestoreWeb](https://github.com/user-attachments/assets/f3cfa72e-1938-456a-9cc7-9152f1cbae67)

# Sharding
## Algemeen overzicht
## Voorbeeld met 2 shards
### Docker Compose
### Werking