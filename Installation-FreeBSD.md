# Installiere ePhonetik auf FreeBSD Server

## Voraussetzungen
### PostgreSQL DB
Installiere PostgreSQL auf FreeBSD per

`$ cd /usr/ports/databases/postgresql94-server/`

`$ sudo make install clean`

(Die Voreinstellungen für die Installation werden übernommen)

Füge in `/etc/rc.conf` die Zeile `postgresql_enable="YES"` ein, um den Datenbankserver beim Systemstart zu starten.
### Node

### ePhonetik
