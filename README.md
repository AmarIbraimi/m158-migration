# M158 – Software-Migration

## Projektbeschreibung
Migration einer Webanwendung auf eine Docker-basierte Container-Umgebung.

## Container
- **Joomla** – Webanwendung (Port 80)
- **MariaDB** – Datenbank (Port 3306)
- **phpMyAdmin** – Datenbankverwaltung (Port 8080)

## Netzwerk
Alle Container laufen im Bridge-Netzwerk `m158-migration_joomla-net`.

## Starten
```bash
docker compose up -d
```

## Autor
Amar Ibraimi | Modul 158 | GBSSG St. Gallen
