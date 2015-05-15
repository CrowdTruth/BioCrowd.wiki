**TODO: Add more details to installation instructions**

 - Install PHP/Nginx/MySQL (or use a Docker container with all of this).
 - Pull code from github.

## Populate database

After configuring the database, the schema for the game can be created with the following artisan command:

```
php artisan migrate --seed
```

Note: if you already have an existing schema and only want to clear the database, use:

```
php artisan migrate:refresh. --seed
```

You can create games from a CSV games file with the following artisan command:

```
php artisan csvseed:games samples/games.csv
```

You can create campaigns from a CSV campaign file with the following artisan command:

```
php artisan csvseed:campaigns samples/campaigns.csv
```
