These instructions are mostly what you need to do to get your onw installation of Dr. Detective running. We assume you have a Linux machine with a web server (PHP enabled) and MySQL running.

```
# cd where_your_web_server_can_see_it
# git clone https://github.com/CrowdTruth/DrDetective.git
# cd DrDetective
```

Point your webserver to serve pages from *where_your_web_server_can_see_it/DrDetective/public*
(Also assuming you have laravel composer)

```
# composer update
```

Make sure your webserver can write to storage folder
```
# chmod 777 /var/www/crowdtruth_game/storage
```

Create MySQL database user and schema

```
mysql> CREATE USER 'GAME_DB_USER'@'localhost' IDENTIFIED BY 'SOME_PASSWORD';
mysql> CREATE DATABASE GAME_SCHEMA;
mysql> GRANT ALL ON GAME_SCHEMA.* TO 'GAME_DB_USER'@'localhost';
```

Update your *app/config/database.php* to have the right database user/password/schema

Create and initialize DB tables:

```
# php artisan migrate
# php artisan db:seed
```

Done!