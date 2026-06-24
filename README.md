# Wiki.js local setup

This local setup follows the official Wiki.js Docker / Docker Compose guidance:

- Wiki.js image: `ghcr.io/requarks/wiki:2`
- Database: PostgreSQL
- Host URL: <http://localhost:8080>

## Commands

Start:

```bash
docker compose up -d
```

Check status:

```bash
docker compose ps
```

View Wiki.js logs:

```bash
docker compose logs -f wiki
```

Stop:

```bash
docker compose down
```

Stop and remove the PostgreSQL data volume:

```bash
docker compose down -v
```
