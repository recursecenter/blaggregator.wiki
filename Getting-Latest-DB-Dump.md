Blaggregator is currently hosted on Heroku and here is how to get the latest db dump

```bash
$ heroku pg:backups public-url --app blaggregator # Create new backup
$ curl -o latest.dump `heroku pg:backups public-url --app blaggregator`  # Download latest backup
```