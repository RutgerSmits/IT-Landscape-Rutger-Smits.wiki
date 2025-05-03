Een NoSQL database is een database waarbij er weinig tot geen SQL een rol speelt in het queryen. Er zijn verschillende soorten NoSQL databases, waaronder key-value databases, column-oriented databases, document-based databases en graph databases.

De voordelen van NoSQL databases liggen in hun flexibele schema's, schaalbaarheid en performantie.

In deze wiki zal de focus gelegd worden op één bepaalde databank MongoDB. MongoDB is een document-based database.

![MongoDBLogo](https://github.com/user-attachments/assets/20cf605e-5da2-4af6-a925-f7fef83d7c67)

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

## Persistentie

Deze database is persistent in de zin dat de collecties en gegevens het verwijderen en heropbouwen van de container overleven. Ze worden namelijk opgeslagen in het Docker Volume mongo_data, dat gemapped wordt naar de directory /data/db van de container.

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
Databases met een zeer grote hoeveelheid gegevens kunnen de capaciteit van één afzonderlijke server te boven gaan. Sharding is de oplossing die MongoDB biedt voor gedistribueerde gegevensopslag.

## Algemeen overzicht
Sharding maakt gebruik van verschillende MongoDB instanties die elk een bepaalde rol opnemen. De _router_ vormt de zichtbare laag voor de clients en presenteert zich naar buiten als een gewone MongoDB instantie. Onder de motorkap zitten verscheidene _shards_ die de router als enige client hebben. Het is dus niet de bedoeling dat extern clients de afzonderlijke shards aanspreken, al laten wij deze mogelijkheid wel open om de technologie te demonstreren. De _configuratie server_ is een meta database die de router helpt bij het coordineren van de shards.

![sharding](https://github.com/user-attachments/assets/5dfc1e58-c36d-426d-a2db-cb300e0607b0)

## Voorbeeld met 2 shards
We bouwen nu met Docker een minimale configuratie met een router, een configuratie server en 2 shards. De compose file ziet er als volgt uit.

```yaml
services:
  # Config Server
  configsvr:
    image: mongo
    container_name: configsvr
    command: ["mongod", "--configsvr", "--replSet", "cfgRS", "--port", "27019"]
    ports:
      - "27019:27019"
    volumes:
      - config_data:/data/db

  # Shard 1
  shard1:
    image: mongo
    container_name: shard1
    command: ["mongod", "--shardsvr", "--replSet", "shard1RS", "--port", "27018"]
    ports:
      - "27018:27018"
    volumes:
      - shard1_data:/data/db

  # Shard 2
  shard2:
    image: mongo
    container_name: shard2
    command: ["mongod", "--shardsvr", "--replSet", "shard2RS", "--port", "27017"]
    ports:
      - "27017:27017"
    volumes:
      - shard2_data:/data/db

  # Router
  mongos:
    image: mongo
    container_name: mongos
    depends_on:
      - configsvr
      - shard1
      - shard2
    command: >
      bash -c '
        echo "Waiting for config server to become PRIMARY...";
        until mongosh --host configsvr --port 27019 --eval "rs.isMaster().ismaster" | grep true; do
          echo "Not yet primary - retrying in 1s..."; sleep 1;
        done;
        echo "Config server ready. Starting mongos...";
        mongos --configdb cfgRS/configsvr:27019
        " &&
        mongosh --port 27018 --eval "
          rs.initiate({_id: \"shard1RS\", members: [{ _id : 0, host : \"shard1:27018\" }]});
        " &&
        mongosh --port 27017 --eval "
          rs.initiate({_id: \"shard2RS\", members: [{ _id : 0, host : \"shard2:27017\" }]});
        "
      '
    ports:
      - "27020:27017"

volumes:
  config_data:
  shard1_data:
  shard2_data:
```

Alle 4 de services zijn gebaseerd op hetzelfde mongo image. De configuratieserver en de afzonderlijke shards hebben persistente volumes. De router heeft dit niet nodig, omdat deze zelf geen gegevens opslaat. De publieke interface is poort 27020 van de localhost, die gemapped wordt naar poort 27017 van de router. Er is ook een shell-script om de router te initialiseren.

Deze code volstaat niet voor een draaiend systeem. Na het uitvoeren van `docker-compose up` is nog wat initialisatie nodig op de afzonderlijke servers. We loggen in op elk van de afzonderlijke containers om een mongoshell-commando uit te voeren.

![35ShardConfig](https://github.com/user-attachments/assets/dc7d1773-d930-4581-b8fd-1f4e3eb6893e)

De initialisatie van de shards gebeurt als volgt:

![36Shard1](https://github.com/user-attachments/assets/241e44e7-f234-441f-8c14-a2b95ad8398f)

![37Shard2](https://github.com/user-attachments/assets/084a20d2-a6a6-4351-980e-22278bee92cc)

We vertellen aan de router waar hij de shards kan vinden.

![38RouterLogIn](https://github.com/user-attachments/assets/27713009-f089-47c1-8303-921d6ad3379a)

![39RouterAddShards](https://github.com/user-attachments/assets/59ff16f7-8527-4cb9-815e-001f9abcf0d7)

### Werking

Nu is de configuratie klaar en kunnen we de gedistribueerde gegevensopslag demonstreren. Als eerste stap creëren we een database en een collection die van sharding gebruik maken.

![40enablesharding](https://github.com/user-attachments/assets/7f1a036d-164d-4d0a-9be4-517a0a562b41)

De tweede parameter zegt dat het attribuut userId zal gebruikt worden om de documenten te verdelen over de verschillende shards. We vertellen de server dat de splitsing zal gebeuren bij de waarde 1000. Alle userIds tot en met 1000 blijven op de primary shard (shard1RS) terwijl userIds vanaf 1001 naar een aparte chunk op shard2RS gaan.

![41splitchunk](https://github.com/user-attachments/assets/efa14a11-8b06-4bdf-a519-305292b3d738)

We creëren nu 2 records en laten de router zelf beslissen waar ze worden opgeslagen.

![42inserts](https://github.com/user-attachments/assets/3affb84b-d1d0-4cf5-839c-b5b1666f6f8c)

Een query op de router laat gewoon de 2 records zien: sharding is transparant.

![43routerQuery](https://github.com/user-attachments/assets/d78bae7a-f104-4e7f-bb43-0fb8d8ad1b80)

Als we echter de afzonderlijke shards als databases queryen, zien we telkens één van de twee documenten.

![BobInShard2](https://github.com/user-attachments/assets/c24b4bcc-1225-4357-9bf9-69f7f77a8f37)

![AliceInShard1](https://github.com/user-attachments/assets/efe41f74-5eab-45c3-8dce-4f3d6fc020e6)
