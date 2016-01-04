Konfiguracja bazy danych Postgres odbywa się następująco:

1. Instalujemy postgresa: <br/>
   `sudo apt-get install postgresql-server-dev-9.3 postgresql-9.3 libpq-dev` 
2. Usuwamy istniejąca bazę danych: <br/>
   `sudo pg_dropcluster --stop 9.3 main`
3. Tworzymy nową bazę danych: <br/>
   `pg_createcluster --start --locale=pl_PL.UTF-8 9.3 main`
4. Zmieniamy użytkownika na postgres: <br/>
   `sudo su postgres`
5. Tworzymy nowego użytkownika w bazie Postgres: <br/>
   `psql -c 'create user kognitywistyka;' -U postgres` 
5. Tworzymy dwie bazy danych - do developmentu i testowania: <br/>
   `psql -c 'create database kognitywistyka_development owner kognitywistyka;' -U postgres` <br/>
   `psql -c 'create database kognitywistyka_test owner kognitywistyka;' -U postgres`
4. Łączymy się z bazą
   `psql`
5. Sprawdzamy, czy bazy zostały utworzone poprawnie:
   `\l`