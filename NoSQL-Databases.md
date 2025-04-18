Een NoSQL database is een database waarbij er weinig tot geen SQL een rol speelt in het queryen. Er zijn verschillende soorten NoSQL databases, waaronder key-value databases, column-oriented databases, document-based databases en graph databases.

De voordelen van NoSQL databases liggen in hun flexibele schema's, schaalbaarheid en performantie.

In deze wiki zal de focus gelegd worden op één bepaalde databank MongoDB. MongoDB is een document-based database.

# MongoDB opstarten

We configureren MongoDB met de nodige beheersoftware Mongo Express. We maken hierbij ook een volume aan om de data te persisteren.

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

# Backup maken en herstellen
### Backup maken

```sh
docker exec mongodb mongodump --username=admin --password=pass --authenticationDatabase=admin --out=/data/backup
```
```sh
docker cp mongodb:/data/backup ./backup
```
De backup is nu succesvol gemaakt.

### Backup herstellen

We gaan nu uittesten of de backup succesvol was door de magweg database te verwijderen en dan te herstellen via de backup.
Verwijder als eerste de magweg database via de Mongo Express interface.
```sh
cp ./backup mongodb:/data/backup
```
```sh
docker exec mongodb mongorestore --username=admin --password=pass --authenticationDatabase=admin /data/backup
```

bovenstaande code is getest en succesvol