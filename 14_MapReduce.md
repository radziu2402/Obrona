# Obliczenia na danych masywnych z wykorzystaniem paradygmatu MapReduce

## Problem – dlaczego potrzebujemy nowego podejścia

Dane masywne, czyli Big Data, charakteryzują się ogromnymi wolumenami sięgającymi petabajtów, dużą prędkością generowania, na przykład strumienie z urządzeń IoT, oraz różnorodnością formatów. Tradycyjne podejście – jeden potężny serwer i relacyjna baza danych – po prostu nie radzi sobie z takimi ilościami. Nie da się kupić wystarczająco dużego jednego serwera, który przetworzy petabajt danych w rozsądnym czasie.

Rozwiązaniem jest przetwarzanie rozproszone – rozkład danych i obliczeń na tysiące zwykłych, tanich serwerów. Ale jak pisać programy, które działają na tysiącach maszyn, radzą sobie z awariami, koordynują przesyłanie danych? To jest właśnie problem, który rozwiązuje MapReduce.

## Paradygmat MapReduce – główna idea

MapReduce to model programowania i implementacja zaproponowana przez Google w 2004 roku w artykule autorstwa Jeffreya Deana i Sanjaya Ghemawata. Kluczowa idea jest prosta i genialna: programista definiuje tylko dwie funkcje – map i reduce – a framework bierze na siebie cały ciężar dystrybucji, koordynacji, obsługi awarii i przesyłania danych.

Najważniejszą zasadą MapReduce jest: nie przenoś danych do kodu, przenoś kod do danych. Zamiast ściągać gigabajty danych z setek serwerów do jednego miejsca, wysyłamy małe programy do serwerów, gdzie dane już są, i tam wykonujemy obliczenia.

## Model danych i trzy fazy

Wszystkie dane w MapReduce reprezentowane są jako pary klucz-wartość. To abstrakcja, która sprawdza się zaskakująco dobrze dla szerokiej gamy problemów.

Faza Map przetwarza porcję danych wejściowych i emituje pary pośrednie klucz-wartość. Każda wywołanie funkcji map jest niezależne – pracuje na osobnym fragmencie danych i nie wie nic o innych wywołaniach. To właśnie pozwala na uruchomienie tysięcy mapperów równolegle, każdego na innym węźle blisko danych.

Między fazą Map a Reduce następuje Shuffle and Sort. Framework automatycznie zbiera wszystkie pośrednie pary, sortuje je według klucza i przesyła do właściwych węzłów Reduce – wszystkie pary z tym samym kluczem trafiają do tego samego Reducera. Ta faza jest wykonywana całkowicie przez framework, bez udziału programisty.

Faza Reduce otrzymuje klucz i listę wszystkich wartości z tym kluczem. Zadaniem reduktora jest agregacja, podsumowanie lub inna operacja na tych wartościach, i emisja wyniku końcowego.

## Przykład – Word Count

Klasycznym przykładem ilustrującym MapReduce jest zliczanie słów, Word Count. Mamy kolekcję milionów dokumentów tekstowych i chcemy policzyć, ile razy pojawia się każde słowo.

Funkcja map otrzymuje identyfikator dokumentu i jego treść, dzieli tekst na słowa i dla każdego słowa emituje parę – słowo i liczba 1. Na przykład dla tekstu „to be or not to be" emituje sześć par: (to, 1), (be, 1), (or, 1), (not, 1), (to, 1), (be, 1).

Shuffle zbiera wszystkie te pary z wszystkich dokumentów i grupuje je: (be, [1, 1, 1, ...]), (not, [1, 1, ...]), i tak dalej.

Funkcja reduce dla każdego słowa sumuje wszystkie jedynki i emituje (słowo, suma). Wynikiem jest słownik z liczbą wystąpień każdego słowa w całym korpusie dokumentów.

## Architektura Hadoop MapReduce

Apache Hadoop jest open-source'ową implementacją MapReduce. Składa się z kilku kluczowych komponentów.

HDFS – Hadoop Distributed File System – to rozproszony system plików. Dane są podzielone na bloki, domyślnie 128 megabajtów, i replikowane na trzy węzły dla odporności na awarie. NameNode przechowuje metadane – gdzie są bloki, jak się nazywają pliki. DataNodes przechowują dane. Kluczowa właściwość HDFS to data locality – framework stara się uruchamiać mappery na tym samym węźle, gdzie są dane, eliminując transfer sieciowy.

YARN – Yet Another Resource Negotiator – to warstwa zarządzania zasobami klastra. ResourceManager wie, ile zasobów CPU i pamięci ma każdy węzeł i alokuje je dla zadań. NodeManager działa na każdym węźle i zarządza kontenerami. ApplicationMaster odpowiada za jeden job – negocjuje zasoby i monitoruje wykonanie.

Przebieg zadania MapReduce: klient wysyła definicję joba do ResourceManagera. ResourceManager uruchamia ApplicationMastera. ApplicationMaster żąda kontenerów do uruchomienia mapperów, najlepiej na węzłach z danymi. Po zakończeniu wszystkich mapperów framework wykonuje shuffle. Następnie uruchamiane są reducery. Wyniki zapisywane są do HDFS.

## Optymalizacje – Combiner i Partitioner

Kombinacja jest kluczową optymalizacją. Combiner to lokalny mini-reduktor działający na wyjściu mappera, zanim dane zostaną wysłane przez sieć. W Word Count combiner lokalnie sumuje liczby dla tego samego słowa na tym samym węźle. Zamiast wysyłać przez sieć (be, 1), (be, 1), (be, 1) dziesięć razy, wysyła (be, 10). Może dramatycznie zmniejszyć ruch sieciowy.

Partitioner decyduje, do którego reduktora trafi dana para. Domyślnie hash klucza modulo liczba reduktorów, co zapewnia równomierny podział. Custom Partitioner pozwala na kontrolowane grupowanie, na przykład żeby wszystkie klucze z tego samego zakresu trafiły do jednego reduktora.

## Wzorce MapReduce

Aggregation Pattern to obliczanie sum, średnich, maksimów. Word Count jest tego przykładem.

Inverted Index jest fundamentem wyszukiwarek. Mapper emituje pary (słowo, identyfikator dokumentu). Reducer dla każdego słowa zbiera listę wszystkich dokumentów, w których wystąpiło. Wynikiem jest odwrócony indeks: słowo do listy dokumentów.

Join polega na połączeniu dwóch zbiorów danych po wspólnym kluczu, analogicznie do SQL JOIN. Reduce-side join oznacza że oba zbiory są przetwarzane przez map z tagiem identyfikującym źródło, a reducer łączy rekordy z obu zbiorów o tym samym kluczu. Map-side join działa gdy jeden zbiór jest mały – ładuje się go w całości do pamięci każdego mappera.

## Ograniczenia Hadoop MapReduce i Apache Spark

Hadoop MapReduce ma poważne ograniczenia. Jest zorientowany na przetwarzanie wsadowe z dużymi opóźnieniami rzędu minut. Iteracyjne algorytmy, jak uczenie maszynowe, wymagają wielu kolejnych jobów MapReduce, z zapisem i odczytem z HDFS między każdą iteracją – co jest bardzo wolne. Nie nadaje się do przetwarzania strumieniowego.

Apache Spark rozwiązuje te problemy. Kluczowa innowacja to przetwarzanie in-memory. Spark trzyma dane w pamięci RAM między operacjami, zamiast zapisywać do dysku. Dzięki temu może być 10 do 100 razy szybszy od Hadoop MapReduce.

Spark używa koncepcji RDD – Resilient Distributed Dataset – odpornego, rozproszonego zbioru danych. Zamiast sztywnego schematu Map-Shuffle-Reduce, Spark pozwala na dowolny graf transformacji DAG. Transformacje jak map, filter, flatMap, join są leniwe – nie są wykonywane, dopóki nie nastąpi akcja jak collect, count, save. To pozwala Sparkowi na optymalizację całego grafu obliczeń przed wykonaniem.

Spark obsługuje zarówno przetwarzanie wsadowe jak i strumieniowe przez Structured Streaming. Spark ML to biblioteka uczenia maszynowego działająca na rozproszonych danych. Spark SQL pozwala na zapytania SQL do rozproszonych danych.

## Lambda i Kappa Architecture

Lambda Architecture to wzorzec dla systemów Big Data łączący przetwarzanie wsadowe i strumieniowe. Warstwa batch przetwarza dane historyczne z pełną dokładnością. Warstwa speed przetwarza dane w czasie rzeczywistym dając przybliżone, ale świeże wyniki. Warstwa serving łączy wyniki z obu warstw.

Kappa Architecture upraszcza to do jednej warstwy strumieniowej – wszystkie dane traktowane są jako strumień, a przetwarzanie historyczne realizowane jest przez odtworzenie strumienia.

## Podsumowanie

MapReduce zrewolucjonizował przetwarzanie danych masywnych, wprowadzając model programowania, który ukrywa złożoność obliczeń rozproszonych za abstrakcją dwóch prostych funkcji. Przeniesienie kodu do danych, automatyczna obsługa awarii przez replikację i speculative execution, oraz horyzontalna skalowalność to fundamenty tego podejścia. Apache Spark przejął pałeczkę, dodając przetwarzanie in-memory i bogaty ekosystem narzędzi. Przyszłość to serverless analytics w chmurze, gdzie infrastruktura jest całkowicie transparentna dla programisty.
