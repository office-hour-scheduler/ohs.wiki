1. Install `docker` and `docker-compose`
2. Run `docker-compose -f docker-compose.db.yml up -d`
3. Run `./create_tables.sh`
4. put these environment variables in a file called `.env` in the root of the repository:

```
export OHS_DB_HOST=127.0.0.1
export OHS_DB_NAME=ohs
export OHS_DB_USER=ohs-user
```

5. Run `source .env` at the root of the repository every time you want to run the back end in a new shell session