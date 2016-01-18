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
Zgłoszenie może mieć wielu autorów, zawsze ma przypisanego redaktora prowadzącego. Może mieć 
również wiele przypisanych wersji artykułu (`ArticleRevision`), które podlegają ocenie.