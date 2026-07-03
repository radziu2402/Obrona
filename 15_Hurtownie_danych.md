# Metody i technologie budowy hurtowni danych

## Czym jest hurtownia danych i po co ją budujemy

Hurtownia danych, po angielsku Data Warehouse lub DWH, to centralne repozytorium danych zbierające informacje z wielu źródeł operacyjnych w celu wspierania analiz biznesowych i podejmowania decyzji.

Klasyczną definicję sformułował William Inmon w 1992 roku. Powiedział, że hurtownia danych jest zorientowanym tematycznie, zintegrowanym, nieulotnym i wariantowanym w czasie zbiorem danych, wspomagającym zarządzanie procesami decyzyjnymi.

Każda z tych cech jest istotna. Zorientowanie tematyczne oznacza, że dane są zorganizowane wokół tematów biznesowych – klientów, produktów, sprzedaży, zamówień – a nie wokół aplikacji, które je generują. Zintegrowanie oznacza, że dane z systemów ERP, CRM, pliki CSV, dane zewnętrzne są ujednolicone – te same nazwy produktów, ta sama waluta, ten sam format daty. Nieulotność oznacza, że raz załadowane dane nie są modyfikowane ani usuwane – hurtownia jest bazą historyczną. Wariantowanie w czasie oznacza, że każdy rekord ma oznaczenie temporalne i możemy analizować jak dane zmieniały się w czasie.

Dlaczego nie analizować danych bezpośrednio z systemów operacyjnych? Bo zapytania analityczne, które agregują dane z milionów transakcji, są bardzo ciężkie i blokowałyby systemy OLTP obsługujące bieżących klientów. Separacja systemów transakcyjnych od analitycznych jest kluczowa.

## Architektura hurtowni danych

Typowa architektura hurtowni danych ma kilka warstw. Dane z systemów źródłowych trafiają przez proces ETL do staging area, czyli obszaru buforowego, gdzie są tymczasowo przechowywane. Stamtąd trafiają do centralnej hurtowni, Enterprise Data Warehouse. Z centrum mogą być zasilane Data Marty – tematyczne podzbiory danych dla poszczególnych działów, na przykład dla finansów, sprzedaży czy HR. Nad całością pracują narzędzia BI i raportowania.

## ETL – Extract, Transform, Load

ETL to trzy fazy zasilania hurtowni danymi i jest kluczowym, często najtrudniejszym elementem całego projektu.

Ekstrakcja to pobieranie danych ze źródeł. Pełna ekstrakcja kopiuje wszystkie dane. Znacznie wydajniejsza jest ekstrakcja inkrementalna, kopiująca tylko dane, które zmieniły się od ostatniego zasilenia. Realizuje się ją przez timestamps, triggery bazodanowe lub CDC – Change Data Capture – które śledzą zmiany na poziomie logu transakcji bazy źródłowej. Narzędzia CDC jak Debezium działają jako konsumenci logu binárnego i emitują strumień zmian.

Transformacja jest najbardziej złożoną fazą. Obejmuje czyszczenie danych – usuwanie duplikatów, obsługę wartości null, korektę błędów. Standaryzację – ujednolicenie formatów dat, walut, kodów pocztowych, nazewnictwa. Wzbogacanie – uzupełnianie danych z zewnętrznych źródeł. Agregację – wstępne obliczenia sum i średnich. Kluczowe jest też mapowanie kluczy naturalnych ze źródeł na klucze surogatne w hurtowni.

Ładowanie to wpisywanie danych do hurtowni. Initial load to pierwsze zasilenie. Inkrementalne zasilenia odbywają się cyklicznie – codziennie, co godzinę. Strategia UPSERT – update or insert – wstawia nowe rekordy i aktualizuje istniejące.

Nowoczesnym wariantem jest ELT – Extract, Load, Transform. Dane są najpierw ładowane surowe do hurtowni, a transformacje wykonywane wewnątrz potężnego silnika hurtowni w SQL. Szczególnie popularne w chmurze, gdzie Snowflake czy BigQuery mają ogromną moc obliczeniową.

## Modelowanie wielowymiarowe – schemat gwiazdy

Hurtownie danych używają specjalnego modelu danych – modelu wielowymiarowego – który jest zoptymalizowany pod kątem zapytań analitycznych, a nie do obsługi transakcji.

Schemat gwiazdy jest najprostszy i najczęstszy. W centrum jest tabela faktów zawierająca miary – kwoty sprzedaży, ilości, marże, koszty – oraz klucze obce do tabel wymiarów. Wokół tabeli faktów rozmieszczone są tabele wymiarów zawierające atrybuty opisowe: wymiar czasu z datą, miesiącem, kwartałem, rokiem; wymiar klienta z imieniem, miastem, segmentem; wymiar produktu z nazwą, kategorią, ceną.

Zapytanie analityczne – na przykład suma sprzedaży per kategoria produktu per kwartał w regionie Polska – sprowadza się do złączenia tabeli faktów z trzema wymiarami i zagregowania. Taka struktura jest zoptymalizowana pod kątem takich właśnie zapytań.

Tabele wymiarów są świadomie zdenormalizowane – wszystkie informacje o produkcie są w jednej tabeli zamiast wielu. To przyspiesza zapytania kosztem pewnej redundancji.

Klucze surogatne to sztuczne, sekwencyjne identyfikatory generowane przez hurtownię, niezależne od kluczy z systemów źródłowych. Pozwalają na integrację danych z różnych źródeł i obsługę historii zmian.

Schemat płatka śniegu normalizuje tabele wymiarów, rozkładając je na wiele powiązanych tabel. Na przykład wymiar produktu jest podzielony na produkt, kategorię i producenta. Zmniejsza redundancję, ale wymaga większej liczby złączeń i zazwyczaj jest wolniejszy.

## SCD – Slowly Changing Dimensions

Kluczowym wyzwaniem w hurtowniach jest obsługa zmian w wymiarach w czasie – co zrobić, gdy klient zmienił adres albo produkt zmienił kategorię.

SCD Type 1, czyli nadpisanie, po prostu aktualizuje rekord. Stara wartość jest tracona. Używany, gdy historia nie jest ważna.

SCD Type 2, najbardziej popularne podejście, dodaje nowy rekord z nową wartością, oznaczając go datą ważności valid_from i valid_to oraz flagą is_current. Stary rekord zostaje z datą zakończenia. Dzięki temu możemy analizować dane historycznie – co klient kupił, gdy mieszkał pod starym adresem.

SCD Type 3 dodaje kolumnę previous_value. Przechowuje tylko jedną poprzednią wartość – prosta w implementacji, ale ograniczona.

## OLAP – wielowymiarowa analiza

OLAP – Online Analytical Processing – to technologia umożliwiająca interaktywną, wielowymiarową analizę danych z hurtowni.

Typowe operacje OLAP: Drill Down to przejście do coraz bardziej szczegółowych danych, na przykład ze sprzedaży rocznej do kwartalnej do miesięcznej. Roll Up to ruch odwrotny – agregacja do wyższego poziomu. Slice to wybór jednego wymiaru – tylko rok 2024. Dice to wybór kilku wymiarów jednocześnie – rok 2024 i produkty elektroniczne i region Polska. Pivot to obrót danych – zamiana wierszy z kolumnami.

MOLAP – Multidimensional OLAP – preoblicza agregaty i przechowuje je w specjalnych wielowymiarowych strukturach zwanych kostkami. Bardzo szybkie zapytania, ale ograniczona elastyczność i duże wymagania pamięciowe. ROLAP – Relational OLAP – przechowuje dane w relacyjnych tabelach i oblicza agregaty w locie. Wolniejszy, ale dowolnie elastyczny.

## Technologie – cloud data warehouses

Tradycyjne hurtownie on-premise – Oracle Exadata, Teradata, IBM Netezza – to drogie, dedykowane rozwiązania. Dziś dominują chmurowe hurtownie danych.

Amazon Redshift to kolumnowa baza danych AWS zoptymalizowana pod analizę, integruje się z S3 przez Redshift Spectrum.

Google BigQuery to serverless hurtownia – nie zarządzasz serwerami, płacisz za przetworzone bajty. Jest kolumnowa, zoptymalizowana pod ogromne zbiory danych, z wbudowanymi możliwościami ML.

Snowflake to nowatorskie rozwiązanie – oddziela przechowywanie danych od mocy obliczeniowej. Dane leżą na S3, a klastry obliczeniowe można skalować niezależnie i zatrzymywać gdy nieużywane. Obsługuje multi-cloud.

Azure Synapse Analytics łączy hurtownię z Data Lake i Spark w jednej platformie.

## Kolumnowe przechowywanie danych

Wszystkie nowoczesne hurtownie używają kolumnowego przechowywania zamiast wierszowego. W tradycyjnej bazie wierszowej kolejne bajty na dysku to kolejne kolumny jednego wiersza. W bazie kolumnowej kolejne bajty to kolejne wartości tej samej kolumny.

To ma ogromne znaczenie dla zapytań analitycznych, które zazwyczaj czytają tylko kilka kolumn z milionów wierszy. W modelu kolumnowym odczytujemy tylko te kolumny, które nas interesują. Dodatkowo kolumny zawierają podobne wartości, co umożliwia świetną kompresję – na przykład kodowanie długości serii dla powtarzających się wartości.

Formaty plików kolumnowych to Parquet i ORC – standardy w ekosystemie Hadoop, i Apache Arrow dla przetwarzania in-memory.

## Data Lake i Data Lakehouse

Data Lake to podejście alternatywne – magazyn przechowujący dane w surowej formie bez narzuconego schematu. Schema-on-read zamiast schema-on-write. Tanie przechowywanie na object storage jak S3 lub GCS. Dane ustrukturyzowane, pół-ustrukturyzowane i niestrukturyzowane razem. Wadą jest ryzyko stania się data swamp – bagnem danych – bez porządnego zarządzania metadanymi i jakością.

Data Lakehouse to hybrydowe podejście łączące zalety obu. Delta Lake, projekt Databricks, dodaje warstwę transakcyjną ACID do plików Parquet na S3. Apache Iceberg, stworzony przez Netflix, realizuje podobne funkcje z naciskiem na zarządzanie schematem. Databricks Lakehouse Platform i platforma Azure Synapse to przykłady komercyjnych lakehouse.

## Podsumowanie

Budowa hurtowni danych to kompleksowe przedsięwzięcie łączące inżynierię danych przez ETL/ELT, modelowanie wielowymiarowe schematem gwiazdy, technologie kolumnowe i OLAP, narzędzia BI i zarządzanie danymi. Kluczem do sukcesu jest jakość danych i solidny model wymiarowy – błędy na etapie modelowania kosztują dziesiątki razy drożej niż błędy w kodzie. Ewolucja od klasycznych on-premise systemów przez chmurowe DWH do Data Lakehouse odzwierciedla dążenie do elastyczności, skalowalności i integracji z uczeniem maszynowym.
