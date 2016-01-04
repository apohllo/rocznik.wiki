Konfiguracja bazy danych Postgres odbywa się następująco:

1. Instalujemy postgresa: <br/>
   `sudo apt-get install postgresql-server-dev-9.3 postgresql-9.3 libpq-dev` 
2. Tworzymy nową bazę: <br/>
   `sudo initdb --locale=pl_PL`
3. Zmieniamy użytkownika na postgres:
   `sudo su postgres`
4. Łączymy się z bazą
   `psql`
5. TBC