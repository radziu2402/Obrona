# Cechy i realizacja transakcji w rozproszonych bazach danych

## Czym jest transakcja i dlaczego jest trudna w środowisku rozproszonym

Transakcja to logiczna jednostka pracy, czyli ciąg operacji na bazie danych, który powinien być wykonany w całości albo wcale. Przykład: przelew bankowy to debetowanie konta nadawcy i kreditowanie konta odbiorcy – obie operacje muszą albo obie się udać, albo obie się nie udać. Przelewu w połowie nie ma.

W przypadku jednej bazy danych na jednym serwerze zarządzanie transakcjami jest stosunkowo proste. Problem zaczyna się w rozproszonych bazach danych, gdzie transakcja obejmuje operacje na wielu węzłach rozmieszczonych w różnych miejscach. Sieć jest zawodna, węzły mogą ulegać awariom, nie ma wspólnego zegara ani wspólnej pamięci. Koordynacja wymagana do zapewnienia spójności staje się fundamentalnie trudna.

## Właściwości ACID

Transakcje, zarówno lokalne jak i rozproszone, opisywane są zbiorem właściwości ACID.

Atomowość, czyli atomicity, oznacza niepodzielność. Transakcja jest atomowa – albo wszystkie jej operacje są wykonane, albo żadna. Realizuje się ją przez Write-Ahead Log, gdzie każda zmiana jest najpierw zapisywana do dziennika na trwałym nośniku, zanim trafi do właściwych danych. Po awarii dziennik pozwala albo dokończyć transakcję, albo ją wycofać.

Spójność, czyli consistency, oznacza, że transakcja prowadzi bazę z jednego spójnego stanu w inny spójny stan. Wszystkie reguły integralności, klucze obce, ograniczenia CHECK, muszą być zachowane po zakończeniu transakcji.

Izolacja, czyli isolation, oznacza, że równoległe transakcje nie widzą nawzajem swoich niezatwierdzonych zmian. Wynik równoległego wykonania transakcji powinien być taki sam jak gdyby wykonały się szeregowo. Realizuje się ją przez blokowanie lub MVCC.

Trwałość, czyli durability, oznacza, że zatwierdzony COMMIT jest trwały nawet po awarii systemu. Realizuje się ją przez Write-Ahead Log i replikację.

## Poziomy izolacji

Standard SQL definiuje cztery poziomy izolacji, które stanowią kompromis między bezpieczeństwem a wydajnością.

READ UNCOMMITTED to najsłabszy poziom – transakcja może czytać niezatwierdzone zmiany innych transakcji. To tzw. dirty read. Prawie nigdy nie powinien być używany.

READ COMMITTED eliminuje dirty read. Transakcja widzi tylko zatwierdzone dane, ale przy powtórnym odczycie tego samego wiersza może zobaczyć inną wartość, bo inna transakcja mogła ją zmienić. To non-repeatable read.

REPEATABLE READ gwarantuje, że ten sam wiersz odczytany dwukrotnie da ten sam wynik. Ale przy powtórnym zapytaniu mogą pojawić się nowe wiersze wstawione przez inną transakcję – phantom read. To domyślny poziom w MySQL InnoDB.

SERIALIZABLE to najsilniejszy poziom – transakcje zachowują się jakby były wykonywane szeregowo. Eliminuje wszystkie anomalie, ale też drastycznie zmniejsza przepustowość przez blokowanie.

## Kontrola współbieżności – blokowanie i MVCC

Najprostszym mechanizmem izolacji jest blokowanie. Protokół 2PL, czyli Two-Phase Locking, dzieli transakcję na dwie fazy: w fazie rosnącej transakcja tylko zakłada blokady, w fazie malejącej tylko je zwalnia. Gwarantuje to serializowalność. Blokady dzielą się na shared – do odczytu, wiele transakcji może mieć jednocześnie, oraz exclusive – do zapisu, wyłączna.

Problem blokowania to zakleszczenia, czyli deadlocki. Dwie transakcje czekają na siebie wzajemnie. Wykrywa się je przez szukanie cykli w grafie zależności oczekiwania i rozwiązuje przez wycofanie jednej z transakcji.

Nowocześniejszym podejściem jest MVCC – Multi-Version Concurrency Control. Zamiast blokować odczyty, system tworzy dla każdej transakcji spójny snapshot danych. Modyfikacje tworzą nowe wersje wierszy ze znacznikami czasu. Odczyty widzą wersje istniejące w momencie startu transakcji, nie blokując zapisów. Zapisy nie blokują odczytów. MVCC stosują PostgreSQL, Oracle, MySQL InnoDB i MongoDB. Dzięki temu odczyty prawie nigdy nie muszą czekać.

## Dwufazowy protokół zatwierdzania – 2PC

W środowisku rozproszonym atomowość transakcji wymaga koordynacji między węzłami. Kluczowym algorytmem jest 2PC – Two-Phase Commit.

Protokół ma dwa uczestników: koordynator, który inicjuje zatwierdzenie, i uczestnicy, czyli węzły wykonujące fragmenty transakcji.

Faza pierwsza to głosowanie. Koordynator wysyła do wszystkich uczestników komunikat PREPARE. Każdy uczestnik sprawdza, czy może zatwierdzić swoją część, zapisuje decyzję do logu i odpowiada YES lub NO. YES oznacza zobowiązanie się do zatwierdzenia – uczestnik jest gotowy i nie może już się wycofać jednostronnie.

Faza druga to decyzja. Jeśli wszyscy odpowiedzieli YES, koordynator wysyła COMMIT do wszystkich. Jeśli choć jeden odpowiedział NO, koordynator wysyła ROLLBACK. Uczestnicy wykonują decyzję i potwierdzają.

2PC gwarantuje atomowość, ale ma poważną wadę – jest protokołem blokującym. Uczestnik, który odpowiedział YES, trzyma blokady i czeka na decyzję koordynatora. Jeśli koordynator ulegnie awarii po zebraniu głosów, uczestnicy są zablokowane w nieokreślonym stanie. To tzw. uncertain state – nie wiedzą, czy zatwierdzić, czy wycofać.

## Twierdzenie CAP i jego konsekwencje

Twierdzenie CAP, sformułowane przez Brewera w 2000 roku, mówi, że rozproszony system danych nie może jednocześnie gwarantować trzech własności.

Consistency, czyli spójność, oznacza że każdy odczyt zwraca najnowszą zatwierdzoną wartość. Availability, czyli dostępność, oznacza że każde żądanie dostaje odpowiedź, choć niekoniecznie aktualną. Partition Tolerance, czyli odporność na partycje, oznacza że system działa mimo utraty komunikacji między węzłami.

Ponieważ partycje sieciowe są nieuniknione, musimy wybierać między spójnością a dostępnością. Systemy CP – jak HBase, Zookeeper, etcd – wybierają spójność kosztem dostępności podczas partycji. Systemy AP – jak Cassandra, DynamoDB, CouchDB – wybierają dostępność kosztem spójności.

Systemy AP realizują model BASE – Basically Available, Soft State, Eventually Consistent. Eventual Consistency, czyli spójność ostateczna, oznacza że po pewnym czasie bez nowych zapisów wszystkie węzły osiągną tę samą wartość. Cassandra na przykład replikuje dane asynchronicznie i pozwala na chwilowe rozbieżności między węzłami.

## Wzorzec SAGA dla mikroserwisów

W architekturze mikroserwisów każdy serwis ma własną bazę danych i 2PC między nimi jest niepraktyczny. Tu stosuje się wzorzec SAGA.

Transakcja biznesowa jest podzielona na sekwencję lokalnych transakcji, po jednej w każdym serwisie. Każda lokalna transakcja publikuje zdarzenie lub wiadomość wyzwalającą następną. Jeśli gdzieś wystąpi błąd, uruchamiane są kompensacyjne transakcje, które cofają efekty poprzednich kroków – ale nie przez rollback, lecz przez odwrotne operacje biznesowe.

SAGA nie gwarantuje izolacji – inne procesy mogą widzieć pośrednie stany. Ale jest odporny na awarie i skaluje się horyzontalnie, co czyni go standardem w architekturach mikroserwisowych.

## Google Spanner i NewSQL

Warto wspomnieć o Spanner – globalnej, rozproszonej bazie danych Google, która łamie potoczne rozumienie CAP. Spanner gwarantuje zewnętrzną spójność transakcji globalnie dzięki TrueTime API – unikalnej kombinacji zegarów GPS i atomowych, która zapewnia dokładne, globalnie zsynchronizowane znaczniki czasu. Rekordy transakcji są koordynowane przez protokół Paxos. To pozwoliło Google stworzyć bazę jednocześnie globalnie spójną i wysokodostępną. CockroachDB to open-source'owa implementacja podobnych idei.

## Podsumowanie

Transakcje w rozproszonych bazach danych to jeden z najtrudniejszych problemów informatyki. ACID – atomowość, spójność, izolacja, trwałość – to pożądany cel, ale twierdzenie CAP nakłada fundamentalne ograniczenia. Protokół 2PC zapewnia atomowość kosztem blokowania. MVCC pozwala na efektywną obsługę współbieżności. W mikroserwisach SAGA zastępuje klasyczne transakcje, a systemy NewSQL jak Spanner i CockroachDB próbują pogodzić ACID ze skalowalnością. Wybór podejścia zależy od wymagań systemu na spójność versus dostępność.
