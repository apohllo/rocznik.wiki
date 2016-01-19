![Model danych](https://drive.google.com/uc?export=view?&id=0B1z5Gw_Jg8sNZGpabmJ4LVphQUk)

## Person - Osoba

`Person` reprezentuje osobę, która odgrywa jakąś rolę w procesie recenzji, jest:
* autorem,
* redaktorem,
* recenzentem.

Jedna osoba może odgrywać wiele ról. Osoba jest niezależna od klasy `User` (użytkownik), która reprezentuje dane
pozwalające na zalogowanie się do systemu. Osoba może być stowarzyszona z użytkownikiem poprzez ten sam
adres e-mail.

## Submission - Zgłoszenie

`Submission` reprezentuje artykuł zgłoszony do publikacji, który ma zostać poddany recenzji. 
Zgłoszenie może mieć wielu autorów (poprzez powiązanie `Authorship`), ma również przypisanego redaktora
prowadzącego (`Person`). Może mieć również wiele przypisanych wersji artykułu (`ArticleRevision`), 
które bezpośrednio podlegają ocenie.

## ArticleRevision - Wersja artykułu

`ArticleRevision` reprezentuje wersję artykułu i charakteryzuje się tym, że przypisany jest do niej plik,
który zawiera treść artykułu. Sama wersja przypisana jest do zgłoszenia oraz podlega recenzji. 
Nie każda wersja jest jednak oceniana - 
np. pierwsza wersja zawiera zwykle imiona i nazwiska autorów, a do oceny wysyłana jest wersja zanonimizowana.

## Review - Recenzja

`Review` reprezentuje recenzję, czyli ocenę wartości merytorycznej artykułu dokonywaną przez recenzenta (`Person`).
Recenzja zawiera treść oraz może być w jednym ze stanów przejściowych (na etapie przygotowywania recenzji)
lub końcowych (wskazujących czy artykuł ma zostać opublikowany, odrzucony, czy też wymaga poprawek).