Blaggregator is currently hosted on Heroku and here is how to get the latest db dump

# Download backup

Create new backup and download it. 

```bash
$ heroku pg:backups public-url --app blaggregator 
$ curl -o latest.dump `heroku pg:backups public-url --app blaggregator` 
```

# Restore backup (locally)

Loads the dump into your local database using the pg_restore tool.

```bash
$ pg_restore --verbose --clean --no-acl --no-owner -h localhost -U sasha -d blaggregator_dev latest.dump
```

# Restore backup on heroku (staging)

```bash
$ heroku pg:backups public-url --app blaggregator   # Get backup url
$ heroku pg:backups restore $BACKUP_URL DATABSE_URL  # $BACKUP_URL is obtained above
```