The deploy process is currently pretty manual. 

- Test stuff locally first. "Testing" in this case involves clicking around, creating new entries, deleting them, and generally manually trying to break it. 

- Push it to staging, and try again to break it. 

    ```bash
    git push staging yourbranch:master
    ```

  - Heroku lets you do [db-to-db copies](https://devcenter.heroku.com/articles/heroku-postgres-backups#direct-database-to-database-copies)

- If that all looks good, deploy to production! Traffic is generally very low at night in the US. People could be notified on Zulip about downtime, but weight it against the spam cost of notifying people of downtime they will never experience.

    ```bash
    git push heroku master:master
    ```

## Rules of thumb

- Avoid pushing things that may break.
- QA really hard, before anything goes out. 

Users' trust is a hard earned thing. Safeguard it!

