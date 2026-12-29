# World Cup Database

A PostgreSQL database of the 2014 and 2018 World Cup knockout games, built for freeCodeCamp's Relational Database course.

## Files

- `insert_data.sh`: loads data from `games.csv` into the database
- `queries.sh`: answers questions about the games
- `worldcup.sql`: dump to rebuild the database

## Tables

- `teams`: 24 teams, each with a unique name
- `games`: 32 games, with year, round, winner, opponent and goals

## Rebuild the database

```bash
psql -U postgres < worldcup.sql
```

## What I practised

Foreign keys, JOINs, SUM, AVG, ROUND, MAX, COUNT, DISTINCT, LIKE and Bash loops.
