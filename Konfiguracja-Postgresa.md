Konfiguracja bazy danych Postgres odbywa się następująco:

1. Instalujemy postgresa: <br/>
   `sudo apt-get install postgresql-server-dev-9.3 postgresql-9.3 libpq-dev` 
2. Usuwamy istniejąca bazę danych: <br/>
   `sudo pg_dropcluster --stop 9.3 main`
2. Dodajemy polskie *locale*: <br/>
   `sudo locale-gen pl_PL.UTF-8 `
3. Tworzymy nową bazę danych: <br/>
   `sudo pg_createcluster --start --locale=pl_PL.UTF-8 9.3 main`
4. Zmieniamy użytkownika na postgres: <br/>
   `sudo su postgres`
5. Tworzymy nowego użytkownika w bazie Postgres: <br/>
   `psql -c 'create user kognitywistyka;' -U postgres` 
5. Pozwalamy użytkownikowi na tworzenie baz danych: <br/>
   `psql -c 'alter user kognitywistyka createdb;' -U postgres`
6. Tworzymy dwie bazy danych - do developmentu i testowania: <br/>
   `psql -c 'create database kognitywistyka_development owner kognitywistyka;' -U postgres` <br/>
   `psql -c 'create database kognitywistyka_test owner kognitywistyka;' -U postgres`
7. Otwieramy plik `/etc/postgresql/9.3/main/pg_hba.conf` i zmieniamy linijkę: <br/>
   `local all all peer` <br/>
   na <br/>
   `local all all trust`
9. Restartujemy serwer: <br/>
   `pg_ctlcluster 9.3 main stop` <br/>
   `pg_ctlcluster 9.3 main start` <br/>
8. Wylogowujemy się z użytkownika `postgres`: <br/>
   `exit`
10. Łączymy się z bazą: <br/>
   `psql -U kognitywistyka kognitywistyka_development`
11. Sprawdzamy, czy bazy zostały utworzone poprawnie:
   `\l` <br/>
   Wynik dla pozycji `kognitywistyka_development` i `kognitywistyka_test` *musi być* identyczny jak niżej: <br/>
```
                                             List of databases
            Name            |     Owner      | Encoding |   Collate   |    Ctype    |   Access privileges   
----------------------------+----------------+----------+-------------+-------------+-----------------------
 kognitywistyka_development | kognitywistyka | UTF8     | pl_PL.UTF-8 | pl_PL.UTF-8 | 
 kognitywistyka_test        | kognitywistyka | UTF8     | pl_PL.UTF-8 | pl_PL.UTF-8 | 
 postgres                   | postgres       | UTF8     | pl_PL.UTF-8 | pl_PL.UTF-8 | 
```