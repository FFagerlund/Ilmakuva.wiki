Postgre asennnus

```
sudo apt update

sudo apt install postgresql postgresql-contrib

sudo systemctl start postgresql.service

sudo -i -u postgres

psql

\q

exit

sudo -u postgres psql

\q

createuser --interactive

sudo -u postgres createuser --interactive

Output
Enter name of role to add: admin
Shall the new role be a superuser? (y/n) y

createdb admin

postgres createdb admin

sudo adduser admin

sudo -i -u admin

psql

sudo -u admin psql

psql -d postgres

\conninfo 
sudo apt update
sudo apt -y upgrade
sudo reboot
```
## Postgre configuration

tiedostoon muutetaan kaikki verkkokortit ja poistetaan kommenttimerkintä
```/etc/postgresql/14/main```

```
listen_addresses = '*'                  # what IP address(es) to listen on;
                                        # comma-separated list of addresses;
                                        # defaults to 'localhost'; use '*' for all
                                        # (change requires restart)
port = 5432                             # (change requires restart)
max_connections = 100                   # (change requires restart)
superuser_reserved_connections = 3      # (change requires restart)
```

```pg_hba.conf```

```
# Database administrative login by Unix domain socket
local   all             postgres                                peer

# TYPE  DATABASE        USER            ADDRESS                 METHOD

# "local" is for Unix domain socket connections only
local   all             all                                     peer
# IPv4 local connections:
host    all             all             127.0.0.1/32            scram-sha-256
# IPv6 local connections:
host    all             all             ::1/128                 scram-sha-256
# Allow connections from local network (intranet VMNet 2)
host    all             all             192.168.192.0/24        scram-sha-256

# Allow replication connections from localhost, by a user with the
# replication privilege.
local   replication     all                      
```

### Lisää PostgreSQL repositorioksi

```
sudo apt -y install gnupg2
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -


echo "deb http://apt.postgresql.org/pub/repos/apt/ `lsb_release -cs`-pgdg main" |sudo tee  /etc/apt/sources.list.d/pgdg.list
```
## Asennetaan PostGIS Ubuntuun

```
sudo apt update
sudo apt install postgis postgresql-12-postgis-3

sudo -i -u postgres

-bash-4.2$ createuser postgis_test
-bash-4.2$ createdb postgis_db -O postgis_test

-bash-4.2$ psql -d postgis_db
psql (11.5 (Debian 11.5-3.pgdg100+1))
Type "help" for help.

postgis_db=# CREATE EXTENSION postgis;
CREATE EXTENSION

postgis_db=# SELECT PostGIS_version();
            postgis_version            
---------------------------------------
 3.5 USE_GEOS=1 USE_PROJ=1 USE_STATS=1
(1 row)
```
Lisättiin Postgrehen uusi database **Ilmakuva** laitettiin postgis extension.