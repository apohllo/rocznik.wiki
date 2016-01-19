Przy pierwszym uruchomieniu systemu (lub po usunięciu bazy danych) konieczne jest doprowadzenie go
do właściwego stanu. 

1. Uruchamiamy system za pomocą polecenia: <br/>
   `rails s`
2. Otwieramy przeglądarkę pod adresem `localhost:3000`
4. Zakładamy konto administratora, np. <br/>
   login: `admin@locahost.com` <br/>
   password: `asdfasdf` 
5. Określamy meta-dane strony: <br/>
   tytuł: `Rocznik kognitywistyczny`  <br/>
   domena: `localhost` <br/>
   adres e-mail: `admin@localhost.com` <br/>
6. W panelu administracyjnym *Storytime* klikamy na *ikonie zębatki* i wybieramy pozycję `Site settings`
7. W formularzu odnajdujemy pozycję `layout` i w menu wybieramy `application`
8. Klikamy `Save` i zamykamy formularz
9. Wracamy pod adres `localhost:3000` - powinien być widoczny właściwy layout
10. W konsoli w katalogu rocznik uruchamiamy polecenie: <br/>
    `rails c`
11. W uruchomionej konsoli Rails wywołujemy polecenie: <br/>
    `User.first.update_attributes(admin: true)`
12. Odświeżamy stronę `locahost:3000` - powinno być widoczne menu administratora

Przy tak skonfigurowanym systemie można pracować nad poszczególnymi zadaniami.