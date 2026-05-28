# Migrationsvorgehen

## Schritte
1. Docker-Netzwerk erstellen: `docker network create migration-net`
2. MariaDB-Container starten
3. Joomla-Container starten und mit MariaDB verbinden
4. phpMyAdmin einrichten
5. Webinstallation im Browser abschliessen

## Starten
```bash
docker compose up -d
```

## Stoppen
```bash
docker compose down
```
