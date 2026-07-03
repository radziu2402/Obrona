# Obiektowy model danych – podstawowe własności i różnice w stosunku do modelu relacyjnego

## Skąd wziął się obiektowy model danych

Żeby zrozumieć, czym jest obiektowy model danych, trzeba najpierw zrozumieć problem, który miał rozwiązać.

Lata 80. i 90. to czas dominacji programowania obiektowego. Aplikacje pisane były w C++, Smalltalku, a potem Javie. W tych językach dane są reprezentowane jako obiekty – mające stan w postaci atrybutów i zachowanie w postaci metod. Obiekty mogą być wzajemnie zagnieżdżone, mogą zawierać kolekcje innych obiektów, mogą być połączone przez referencje.

Tymczasem bazy danych opierały się na modelu relacyjnym, gdzie dane są przechowywane w płaskich tabelach z atomowymi wartościami. Żeby zapisać obiekt z języka programowania do bazy relacyjnej, trzeba go "rozłożyć" na tabele i kolumny. Żeby odczytać, trzeba wykonać JOIN-y i ponownie złożyć w obiekt. To żmudna, powtarzalna robota zwana mapowaniem obiektowo-relacyjnym. Ten problem ma swoją oficjalną nazwę – impedance mismatch, czyli różnica impedancji między modelem obiektowym a relacyjnym.

Pomysł obiektowych baz danych był prosty: a może zamiast mapować obiekty na tabele, przechowywać obiekty bezpośrednio tak jak istnieją w pamięci aplikacji?

## Podstawowe własności obiektowego modelu danych

Obiektowy model danych definiuje kilka kluczowych pojęć, które bezpośrednio odpowiadają pojęciom z programowania obiektowego.

Obiekt to podstawowa jednostka danych. Łączy stan – atrybuty – z zachowaniem – metodami. Na przykład obiekt Klient ma atrybuty imię, nazwisko, adres i kolekcję zamówień, oraz metody obliczRabat, dodajZamówienie. Zarówno dane jak i operacje są ze sobą ściśle powiązane.

Tożsamość obiektu, w skrócie OID, to unikalny, niezmienny identyfikator generowany przez system. To fundamentalna różnica od modelu relacyjnego, gdzie tożsamość rekordu to wartość klucza głównego zdefiniowana przez użytkownika. OID istnieje niezależnie od wartości atrybutów – dwa obiekty mogą mieć dokładnie te same atrybuty, ale różne OID, i są uważane za różne obiekty. Referencja między obiektami opiera się na OID, co umożliwia nawigację bez JOIN-ów.

Enkapsulacja oznacza, że atrybuty są ukryte, a dostęp do nich odbywa się przez metody. Baza danych może wywoływać metody obiektów – zapewniając spójność i kontrolę dostępu.

Dziedziczenie jest obsługiwane natywnie. Możemy zdefiniować hierarchię klas: Osoba ma atrybuty id, imię, nazwisko; Pracownik dziedziczy po Osobie i dodaje stanowisko i pensję; Menedżer dziedziczy po Pracowniku i dodaje budżet i listę podwładnych. Hierarchia klas jest jednocześnie hierarchią typów obiektów w bazie.

Polimorfizm pozwala na kolekcję obiektów różnych typów pod jednym interfejsem – kolekcja Osoba może zawierać zarówno Pracowników jak i Klientów, a operacja „pobierzImię" działa poprawnie dla każdego.

Złożone typy danych to kolejna kluczowa własność. Atrybuty mogą być kolekcjami – zbiorem, listą, wielozbiorem – i mogą zawierać inne obiekty. Nie ma ograniczenia do atomowych wartości jak w relacyjnym.

## OQL – Object Query Language

Obiektowe bazy danych mają własny język zapytań – OQL, standardyzowany przez organizację ODMG. OQL jest podobny do SQL, ale uwzględnia hierarchię klas i nawigację przez referencje.

Na przykład zapytanie: wybierz imię klienta i jego zamówienia, gdzie klient mieszka w Warszawie i ma przynajmniej jedno zamówienie powyżej tysiąca złotych. W OQL navigacja przez zamówienia odbywa się bezpośrednio przez atrybut klient.zamówienia, bez żadnego JOIN. To wielka zaleta – zapytania są bardziej naturalne i czytelne.

## Porównanie modeli – obiektowy vs relacyjny

Porównując oba modele, widzimy fundamentalne różnice.

W modelu relacyjnym podstawową jednostką jest wiersz tabeli. Tożsamość to wartość klucza głównego. Struktura jest płaska i atomowa. Relacje między danymi wyrażane są przez klucze obce i JOIN-y. Nie ma dziedziczenia ani metod. SQL jest bardzo dojrzały i bogaty. Optymalizator zapytań jest świetny dla danych tabelarycznych.

W modelu obiektowym jednostką jest obiekt z OID. Tożsamość jest niezależna od wartości. Struktury mogą być zagnieżdżone i zawierać kolekcje. Relacje wyrażane przez referencje OID bez JOIN-ów. Dziedziczenie i polimorfizm są natywne. Metody są częścią definicji obiektów. Impedance mismatch z językami OOP jest minimalny.

Jednak obiektowe bazy danych nie zrewolucjonizowały rynku. Dlaczego? Brak jednego dominującego standardu przy bardzo dojrzałym SQL. Słabsze narzędzia do ad-hoc analytics – relacyjny optymalizator jest niezwykle dopracowany. Opór istniejących systemów relacyjnych. Niszowe zastosowania – model obiektowy naprawdę świeci w CAD, GIS, telekomunikacji i multimedia, gdzie dane są naturalnie hierarchiczne i złożone.

## ORDBMS – podejście hybrydowe

Kompromisowym i najbardziej udanym podejściem jest ORDBMS – Object-Relational Database Management System. Rozszerza SQL o elementy obiektowe bez porzucania fundamentów relacyjnych.

Najlepszym przykładem jest PostgreSQL. Pozwala on na definiowanie własnych typów złożonych przez CREATE TYPE. Tabele mogą zawierać kolumny tych typów, a nawet tablice złożonych typów. Dziedziczenie tabel jest możliwe – tabela Pracownicy może dziedziczyć po tabeli Osoby, automatycznie dziedzicząc jej kolumny. JSONB umożliwia przechowywanie dokumentów JSON z pełnym indeksowaniem i wyszukiwaniem. Własne funkcje i operatory można definiować dla własnych typów.

Oracle też oferuje typy obiektowe, VARRAY i NESTED TABLE, a nawet referencje REF do wierszy-obiektów.

## ORM – praktyczne rozwiązanie impedance mismatch

W praktyce największą popularność zdobyło podejście ORM – Object-Relational Mapping. Zamiast zmieniać bazę danych, zmieniono warstwę pośrednią między aplikacją a relacyjną bazą.

ORM automatycznie mapuje klasy Java czy Python na tabele, pola na kolumny, kolekcje na relacje jeden-do-wielu. Programista pracuje z obiektami, a ORM w tle generuje SQL.

Hibernate i JPA to standard w Javie. Encje oznacza się adnotacjami, które definiują mapowanie. Programista wywołuje repository.save(obiekt) zamiast pisać INSERT. Framework zarządza sesjami, transakcjami, lazy loading kolekcji i cache'owaniem.

SQLAlchemy w Pythonie, Entity Framework w C#, ActiveRecord w Ruby, Eloquent w PHP, Prisma w TypeScript – każdy język ma swój ORM.

ORM ma jednak swoje pułapki. N+1 problem polega na tym, że pobranie listy obiektów i dla każdego dostęp do kolekcji generuje N+1 zapytań zamiast jednego z JOIN-em. Złożone zapytania analityczne często trudno wyrazić przez ORM – lepiej napisać bezpośrednio w SQL przez native query. To tzw. leaky abstraction.

## Kiedy co wybrać

Model relacyjny wygrywa dla systemów transakcyjnych, ERP, bankowych, wszędzie gdzie dane mają regularną, tabelaryczną strukturę i potrzebna jest zaawansowana analityka SQL.

Obiektowe bazy danych mają przewagę dla złożonych danych inżynierskich – CAD, CAM, modele 3D, gdzie obiekt jest siecią tysięcy powiązanych komponentów. GIS – dane przestrzenne z hierarchiami geometrii. Telekomunikacja – modele sieci połączeń.

Dziś coraz większą rolę odgrywają grafowe bazy danych jak Neo4j, które naturalnie obsługują powiązane sieci danych. Oraz dokumentowe NoSQL jak MongoDB, które przechowują JSON-y jako dokumenty, oferując elastyczność struktury bez ścisłego schematu.

## Podsumowanie

Obiektowy model danych oferuje naturalne odwzorowanie programistycznych struktur obiektowych w bazie danych. Enkapsulacja, dziedziczenie, polimorfizm i złożone typy eliminują impedance mismatch. Jednak brak standaryzacji, słabsze narzędzia analityczne i wysoka dojrzałość ekosystemu relacyjnego sprawiły, że obiektowe bazy danych pozostały niszowe. Dominuje podejście hybrydowe: ORDBMS jak PostgreSQL lub ORM jak Hibernate łączą świat obiektowy z potęgą relacyjnych silników. NoSQL i grafowe bazy danych wypełniają luki tam, gdzie ani relacyjny ani obiektowy model nie jest optymalny.
