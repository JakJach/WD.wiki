
## Klasy zdefiniowane w dziedzinie problemu, opis atrybutów

|Klasa | Atrybuty | Opis|
|------|----------|-----|
|Student | Name | Imię studenta|
||Surname|Nazwisko użytkownika|
||Email|E-mail konieczny do zalogowania się do systemu|
||Password|Hasło logowania do systemu|
||Department|Nazwa wydziału|
|Teacher|Name|Imię użytkownika|
||Surname|Nazwisko użytkownika|
||Email|E-mail konieczny do zalogowania się do systemu|
||Password|Hasło logowania do systemu|
||Department|Nazwa wydziału|
||Role (isPromotor/isPreviewer)|Parametr opisujący funkcję użytkownika systemu (Promotor/Recenzent)|
|University Employee|Name|Imię użytkownika|
||Surname|Nazwisko użytkownika|
||Email|E-mail konieczny do zalogowania się do systemu|
||Password|Hasło logowania do systemu|
||Department|Nazwa wydziału|
||Role (isEmployee/isCommittee)|Parametr opisujący funkcję użytkownika systemu (Pracownik Uczelni/Komisja)|
|Thesis|Title|Tytuł pracy dyplomowej
||Thesis Defences|Dane dotyczące obrony pracy|
||Student|Dane Studenta realizującego daną pracę |
||Promotor|Dane Promotora przypisanego do danej pracy |
||Reviewer|Dane Recenzenta przypisanego do danej pracy |
||Acceptant|Dane Pracownika Uczelni przypisanego do danej pracy |
||Committee|Dane Komisji zatwierdzającej dany temat pracy |
||Department|Informacje o wydziale na którym realizowana jest dana praca|
||Thesis Files|Dane dotyczące plików dotyczących pracy |
||Status (isAccepted/isPublished/isTaken/isSubmitted/isDefended)|Status pracy dyplomowej (Zaakceptowana/Opublikowana/Przypisana do studenta/Złożona w systemie/Obroniona)|
|Thesis Files|File Name|Nazwa pliku|
||Upload Date|Data dodania pliku|
|Thesis Defense|Defence Date|Data obrony|
||Commission Members|Dane członków komisji dyplomowej|
||Grade|Ocena uzyskana z obrony|

