# Installiere ePhonetik auf FreeBSD Server

## Voraussetzungen
### PostgreSQL DB
Installiere PostgreSQL auf FreeBSD per    
`$ cd /usr/ports/databases/postgresql94-server/`    
`$ sudo make install clean`

(Die Voreinstellungen für die Installation werden übernommen)

Füge in `/etc/rc.conf` die Zeile `postgresql_enable="YES"` ein, um den Datenbankserver beim Systemstart zu starten.

Initialisiere die Verzeichnisse von PostgreSQL mit    
`sudo /usr/local/etc/rc.d/postgresql initdb`

Starte den Datenbankserver per    
`sudo /usr/local/etc/rc.d/postgresql start`

Lege in PostgreSQL den user "postgres" an mit    
`$ sudo su pgsql`    
`$ createuser -sdrP postgres`

### Node & NPM

Installiere node per   
`$ cd /usr/ports/www/node`    
`$ sudo make install clean`   
(Mit Voreinstellungen).

Installiere npm per   
`$ cd /usr/ports/www/npm`    
`$ sudo make install clean`   
(Mit Voreinstellungen, derzeit insbesondere node als Backend.).

## Git   
Installiere per   
`$ cd /usr/ports/devel/git`   
`$ sudo make install clean`   

## Installation ePhonetik
