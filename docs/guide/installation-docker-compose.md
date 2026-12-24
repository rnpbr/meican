## MEICAN Docker

### Requirements:
* <a href="https://docs.docker.com/install">Docker</a>
* <a href="https://docs.docker.com/compose/install">Docker Compose</a>


### Instructions to run:


1- In the root directory, open the file'.env' to configure your credentials;

   - You must configure the following items:
   
     * MYSQL_ROOT_PASSWORD
    
     * MYSQL_DATABASE
    
     * MYSQL_USER
    
     * MYSQL_PASSWORD
     
     * MEICAN_PORT
     
     * MEICAN_VERSION
        
        
2- Run the following command in the root directory: (Choose between development or production mode)

  - For Development mode: ```docker-compose -f docker-compose.yml -f docker-compose.dev.yml -p meican up --build```
  - For Production mode: ```docker-compose -f docker-compose.yml -f docker-compose.prod.yml -p meican up --build```
  


3- After, MEICAN will be available at localhost in port configured using the `MEICAN_PORT` parameter, with one user created:

```
user: master
pass: master
```

### Troubleshooting: database connection errors after editing `.env`

MySQL only creates the database, the application user and the root password the first time the `db-meican` volume is initialized. If you change the `MYSQL_*` credentials in `.env` after a first run, the container reuses the existing volume with the old credentials: the app cannot connect, `php yii migrate` fails with a database connection error, and the root password you set in the edited `.env` seems to be unknown (see issue #80).

To fix it, either restore the credentials used in the first run, or start over with a clean database:

```
docker-compose -f docker-compose.yml -f docker-compose.dev.yml -p meican down -v
docker-compose -f docker-compose.yml -f docker-compose.dev.yml -p meican up --build
```

(For production mode, use the same `-f` combination as in the `up` command above.)

**Warning:** `down -v` removes the `db-meican` volume, so all data stored by MEICAN is deleted. Back up the database first if you need to keep it.

If you are doing a upgrade, go back to [Upgrade Guide](https://github.com/ufrgs-hyman/meican/blob/master/docs/guide/upgrade.md). If this is not your case, next step is set parameters and configure the app. Look the [Configuration Guide](https://github.com/ufrgs-hyman/meican/blob/master/docs/guide/configuration.md).

