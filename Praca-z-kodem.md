1. Pracę z kodem rozpoczynamy od sklonowania repozytorium na własne konto na githubie. 
   Robimy to klikając guzik "fork", który znajduje się po prawej stronie na górze tej strony.
2. Następnie pobieramy kod repozytorium na własny komputer: <br/>
   `git clone <adres_repozytorium>` <br/> np. <br/>
   `git clone https://github.com/robson3999/rocznik.git`
3. Przed rozpoczęciem pracy musimy skonfigurować bazę danych Postgres: [[Konfiguracja-Postgresa]]
4. Po pobraniu kodu przechodzimy do katalogu `rocznik`: <br/>
   `cd  rocznik` <br/>
   i pobieramy zależności projektu: <br/>
   `bundle`
4. Następnie konfigurujemy bazę danych oraz ładujemy do nie przykładowe dane: <br/>
   `rake db:migrate` <br/>
   `rake db:seed` <br/>
4. Jeśli ten krok powiedzie się, to powinniśmy móc uruchomić aplikację: <br/>
   `rails s` 
4. Strona dostępna jest pod adresem: http://localhost:3000 <br/>
   Dane do logowania to: <br/>
   login: `admin@admin.com` <br/>
   hasło: `asdfasdf`
4. Po weryfikacji działania strony przerywamy je wprowadzając kombinację `Ctrl+C` (w konsoli - tam gdzie
   wywołaliśmy poleceni `rails s`).
5. Następnie rozpoczynamy pracę nad kodem w nowym *branchu* (gałęzi kodu). Gałąź bierze nazwę od konkretnego
   numeru i nazwy zgłoszenia. Przykładowo jeśli pracujemy nad zgłoszeniem #87, to tworzymy następującą 
   gałąź kodu: <br/>
   `git checkout -b 87-dodanie-nazwiska`
5. Po zaimplementowaniu nowej funkcjonalności pamiętamy o tym, żeby napisać i uruchomić testy, które
   weryfikują poprawność jej działania. Testy uruchamiane są za pomocą polecenia: <br/>
   `rake`
6. Po zakończeniu pracy nad kodem dodajemy zmiany do lokalnego repozytorium: <br/>
   `git add .` <br/>
   `git commit -m "Dodanie własnego nazwiska"` <br/>
7. Następnie wysyłamy je na githuba. Ważne jest aby *nazwa gałęzi na githubie była taka jak nazwa gałęzi lokalnej*.
   Np. dla poprzedniego zgłoszenia polecenie to będzie wyglądało następująco: <br/>
   `git push origin 87-dodanie-nazwiska`
8. Następnie na stronie githuba wysyłamy tzw. *pull-request*. Robimy to na stronie głównej *naszego projektu*,
   klikając guzik "new pull request". W formularzu po lewej stronie powinna znaleźć się gałąź 
   `master` z repozytorium `github.com/apohllo/rocznik` a po prawej nasza gałąź, w której dodaliśmy zmiany.
9. Jeśli okaże się, że konieczne jest wprowadzenie dodatkowych zmian, to robimy to powtarzając kroki 11 i 12.
   Zmiany te od razu pojawią się w naszym *pull-requeście*.
10. Czasami okaże się, że *pull request* nie może być automatyczne zmergowany (informuje o tym komunikat na 
    stronie tworzenia *pull requestu*). Wtedy konieczne jest dostosowanie własnego kodu do zmian, które
    zaszły w głównej gałęzi projektu, czyli `apohllo/master`. Pobranie zmian wymaga najpierw dodania nowego
    zdalnego repozytorium `apohllo` (wykonujemy tylko raz dla swojego repozytorium): <br/>
    `git remote add apohllo https://github.com/apohllo/rocznik.git`
11. Następnie pobieramy zmiany z głównego repozytorium `apohllo` z gałęzi `master`: <br/>
    `git pull apohllo master`
12. Następnie rozwiązujemy konflikt. Po jego usunięciu powtarzamy kroki 11 i 12.