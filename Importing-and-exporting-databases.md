
## Exporting databases from MySQL inside Docker

To quickly export a database from a Docker container:

```
#!/bin/sh

# Export MySQL databases from a Docker container
# Change the variables for your setup

PROJECT=<some name>
CONTAINER=<the docker sql container name>
DBUSER=root
DBNAME=<db name>
TIME=$(date +"%Y%m%d-%H%M%S")
MONTHSTAMP=$(date +"%Y_%m")
NAME=$PROJECT-local-$TIME

PROJECT_LOCATION=<wherever you keep your project>
BACKUP_LOCATION=<wherever you keep you backups>$MONTHSTAMP

echo -e "Exporting and compressing database '"$DBNAME"'"
docker exec $CONTAINER mysqldump -u $DBUSER $DBNAME > $NAME.sql
tar -zcf $NAME.sql.gz $NAME.sql
rm -f $NAME.sql
echo -e "Created backup "$NAME.sql.gz

if [ -d $BACKUP_LOCATION ]; then
    echo -e "Moving backup "$NAME.sql.gz" to "$BACKUP_LOCATION
    mv $NAME.sql.gz $BACKUP_LOCATION/
    echo "Done!"
fi
```

## Importing database dumps into a database inside Docker (assumes Drupal)

Place an uncompressed copy of the database in your project root, then open a command line inside the docker container:

`$ drush sql-cli < my_database.sql`