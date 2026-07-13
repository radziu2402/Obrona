# Transkrypcja obrony — ~10–11 minut
### Efektywność mechanizmów przetwarzania równoległego w Java Stream API

---

## Slajd 1 — Tytuł (~35 sek)

Dzień dobry, nazywam się Radosław Zimoch, promotorem mojej pracy jest dr inż. Tomasz Kubik z Wydziału Informatyki i Telekomunikacji.

Praca dotyczy równoległości w Javie — a konkretnie mechanizmu `parallelStream()`, który jest częścią Java Stream API. Chciałem odpowiedzieć na pytanie: kiedy ten mechanizm faktycznie przyspiesza program, kiedy go spowalnia, i co dokładnie o tym decyduje.

---

## Slajd 2 — Motywacja (~90 sek)

Java 8 dała programistom bardzo kuszącą obietnicę: masz wolny kod? Zmień jedno słowo — `stream()` na `parallelStream()` — i program zacznie korzystać ze wszystkich rdzeni procesora.

Problem w tym, że ta obietnica bardzo często nie działa tak jak się spodziewamy. Badanie z 2020 roku, które przejrzało tysiące projektów open-source, wykazało że aż 78% zastosowań `parallelStream()` jest nieefektywnych lub wręcz błędnych.

Skąd ten problem? Java Stream API bazuje na interfejsach funkcyjnych i wyrażeniach lambda — to bardzo nowoczesny, czytelny styl programowania. Programiści chętnie z niego korzystają, bo kod wygląda elegancko, ale często nie zastanawiają się nad tym co dzieje się pod spodem.

A pod spodem kryje się cała maszyna — widzą to Państwo na diagramie po prawej. Wywołanie `parallelStream()` uruchamia sekwencję operacji: JVM musi podzielić kolekcję na fragmenty, rozesłać je do wątków z puli Fork/Join, zebrać wyniki cząstkowe i połączyć je w jeden rezultat. Każdy z tych kroków kosztuje czas. Przy małym zbiorze danych albo przy złej strukturze kolekcji — ten koszt bywa większy niż cały zysk z równoległości.

Cel pracy, który widoczny jest po prawej stronie — to było zmierzenie empirycznie kiedy i dlaczego to działa, żeby podać inżynierowi konkretne liczby zamiast ogólnych intuicji.

---

## Slajd 3 — Teoria (~65 sek)

Zanim przejdę do wyników, chciałbym krótko przedstawić podstawy teoretyczne, które wyznaczały ramy badania i pozwoliły formułować hipotezy.

Pierwsze z nich to **prawo Amdahla**. Mówi ono, że każdy program zawiera fragment, który nie da się zrównoleglić — uruchomienie wątków, podział danych, scalanie wyników. Ten fragment wyznacza twardy sufit przyspieszenia, którego nie da się przekroczyć bez względu na liczbę rdzeni. Przykład: jeśli tylko 5% programu zawsze działa sekwencyjnie, to maksymalne możliwe przyspieszenie wynosi 20 razy — i nic ponad to.

Drugie narzędzie to **model N·Q**, który odpowiada na bardziej praktyczne pytanie: od jakiego rozmiaru zbioru danych w ogóle warto uruchamiać równoległość? Każde wywołanie `parallelStream()` wiąże się z pewnym stałym kosztem startowym. Żeby się opłacało, czas faktycznych obliczeń musi ten koszt wyraźnie przewyższać — matematycznie: N razy Q musi być dużo większe od T startowego, gdzie N to liczba elementów, a Q to czas przetworzenia jednego elementu. Stąd wniosek: im droższa operacja na pojedynczym elemencie, tym szybciej równoległość staje się opłacalna.

---

## Slajd 4 — Metodyka (~55 sek)

Wszystkie benchmarki pisałem w JMH, czyli Java Microbenchmark Harness. To framework stworzony specjalnie do pomiarów wydajności w środowisku JVM, który rozwiązuje dwa największe problemy tego rodzaju pomiarów: kontroluje rozgrzewanie kompilatora JIT — uruchamia kod wielokrotnie przed właściwym pomiarem, żeby kompilator zdążył wygenerować optymalne instrukcje maszynowe — oraz izoluje losowe skoki garbage collectora, wymuszając zbiórkę śmieci przed każdą iteracją. Bez tych mechanizmów wyniki byłyby niedeterministyczne i niemierzalne w sensie naukowym.

Środowisko: Ryzen 7 7800X3D, OpenJDK 25. Każdy wynik to średnia z 30 przebiegów przy marginesie błędu poniżej 3,3%.

Mierzyłem sześć obszarów: pięć różnych struktur danych, próg opłacalności dla różnych typów operacji, zachowanie zadań CPU-bound i I/O-bound, weryfikację prawa Amdahla, cztery własne implementacje mechanizmu Spliterator oraz dwanaście różnych operacji terminalnych.

Kluczowe wyniki powtórzyłem na Intel i5 z 8-megabajtowym cache'em L3 — żeby oddzielić to co jest zasługą algorytmu od tego co jest zasługą bardzo dużego cache'u Ryzena.

---

## Slajd 5 — Hipotezy (~45 sek)

Przed badaniami sformułowałem sześć hipotez, które miały kierować doborem eksperymentów.

H1 zakładała, że struktury z ciągłą pamięcią — ArrayList i long[] — będą zawsze szybsze od struktur wskaźnikowych jak LinkedList czy TreeSet. H2 mówiła, że im droższa operacja na pojedynczym elemencie, tym niższy próg opłacalności równoległości. H3 przewidywała, że zadania obliczeniowe będą dobrze skalować z liczbą wątków, natomiast zadania I/O zagłodzą pulę. H4 zakładała, że mechanizm kradzieży zadań w Fork/Join wyrówna nierówny podział pracy. H5 twierdziła, że błąd w implementacji własnego Spliteratora dramatycznie spowolni program przy dużych zbiorach. I H6 — że operacje wymagające scalania cząstkowych wyników dadzą gorsze przyspieszenie niż proste agregacje.

Zaraz zobaczą Państwo co z każdej z tych hipotez wynikło.

---

## Slajd 6 — Struktury danych (~95 sek)

Pierwsza seria wyników dotyczy wpływu struktury danych na efektywność równoległości.

Na wykresie po lewej widać jak różne kolekcje zachowują się wraz ze wzrostem liczby elementów. ArrayList i long[] rosną regularnie i przewidywalnie. TreeSet osiąga przyspieszenie 8,71 razy przy milionie elementów.

Ale LinkedList — przy każdym rozmiarze zbioru wypada gorzej niż wersja sekwencyjna. Wynik poniżej 1,0 oznacza, że równoległość aktywnie pogarsza czas działania programu. Przyczyna jest prosta: żeby podzielić listę wiązaną na fragmenty, JVM musi ją przejść od początku do środka — to operacja O(N). Ten liniowy koszt podziału rośnie proporcjonalnie z rozmiarem zbioru i pochłania cały zysk z równoległości. To jest bezpośredni argument za tym, żeby nigdy nie używać LinkedList z parallelStream.

Teraz bardziej zaskakująca obserwacja — tabela po prawej. TreeSet na Ryzenie osiąga 8,71, ale dokładnie ten sam kod na Intel i5 z 8-megabajtowym cache'em — zaledwie 3,13. To prawie trzykrotna różnica przy identycznym algorytmie. Wyjaśnienie: węzły TreeSet są porozrzucane po pamięci, a cała kolekcja mieściła się w 96-megabajtowym cache'u Ryzena. Na Intelu węzły są ładowane z wolniejszej pamięci RAM i wątki czekają na dane.

To bezpośrednio obala hipotezę H1 — struktury wskaźnikowe mogą bić tablicowe, ale to efekt sprzętowy, nie algorytmiczny. Na typowym sprzęcie tablicowe wracają na prowadzenie.

---

## Slajd 7 — Spliteratory (~75 sek)

W ramach pracy napisałem cztery własne implementacje Spliteratora — czyli komponentu odpowiedzialnego za podział kolekcji między wątki w mechanizmie Fork/Join.

Wyniki są dość wymowne. Pierwsza implementacja — SkipSpliterator — zawierała błąd w logice wyznaczania punktu podziału. Przy stu tysiącach elementów była 408 razy wolniejsza niż wbudowany mechanizm JDK. Co istotne: przy tysiącu elementów ten sam błąd powodował tylko trzykrotne spowolnienie, więc był praktycznie niewidoczny. Degeneracja ujawnia się dopiero przy dziesiątkach tysięcy elementów — to właśnie potwierdza hipotezę H5 i jest argumentem za testowaniem implementacji w wielu dekadach N.

BatchSpliterator poszedł w przeciwnym kierunku i okazał się sukcesem. Zamiast przetwarzać elementy jeden po jednym, zebrałem je w paczki i użyłem wewnętrznie zwykłej pętli for. Kompilator JIT potrafi wektoryzować taką pętlę — czyli wykonywać wiele operacji jednocześnie jedną instrukcją SIMD. Efekt: 8% lepiej niż wbudowany JDK, bez żadnych zmian w logice aplikacji, wyłącznie przez zmianę sposobu iteracji.

---

## Slajd 8 — Operacje terminalne (~65 sek)

Kolejna seria wyników dotyczy wyboru operacji terminalnej — czyli tego co piszemy na końcu strumienia, żeby skonsumować wyniki.

Na wykresie widać rozpiętość przyspieszenia. Na górze: `summingLong()` — 14,42 razy szybciej niż sekwencyjnie. Na dole: `toMap()` — 0,58, czyli program działa wolniej niż bez równoległości.

Dlaczego `summingLong()` skaluje się tak dobrze? Każdy wątek trzyma swój lokalny akumulator, zlicza niezależnie, bez żadnych blokad, a garbage collector nie dotyka tych danych w trakcie pracy. `toMap()` robi odwrotność — wątki muszą synchronizować dostęp do wspólnej mapy przy każdym wstawieniu, co przy 15 wątkach zamienia się w kolejkę oczekujących.

Rozpiętość między najlepszym a najgorszym wynikiem to 25 razy. To więcej niż wynosi jakikolwiek zysk ze zrównoleglenia samego w sobie. Innymi słowy: wybór operacji terminalnej ma tu większy wpływ na wydajność niż sama decyzja o użyciu `parallelStream()`. To częściowo obala hipotezę H6 — bo nie samo scalanie wyników, ale też alokacja pamięci i synchronizacja są kluczowe.

---

## Slajd 9 — Kiedy się opłaca + Amdahl (~75 sek)

Wróćmy teraz do pytania, które jest punktem wyjścia dla każdego praktyka: kiedy w ogóle warto sięgać po `parallelStream()`?

Każde wywołanie wiąże się z pewnym stałym kosztem startowym — około 4,5 mikrosekundy — tyle zajmuje zainicjowanie puli, podział kolekcji i rozesłanie zadań do wątków. Dla prostego sumowania elementów long[] granica opłacalności wypada przy około 12 tysiącach elementów — poniżej tej wartości wersja sekwencyjna jest szybsza. Natomiast dla droższej operacji — na przykład testu pierwszości liczby — ta granica schodzi do zaledwie 2 tysięcy elementów, bo pojedynczy element kosztuje wielokrotnie więcej, więc iloczyn N razy Q szybciej przekracza koszt startowy. To bezpośrednio potwierdza hipotezę H2.

Po prawej stronie slajdu mamy weryfikację prawa Amdahla. Zmierzyłem, że Fork/Join zawsze ma około 7% sekwencyjnego narzutu — tyle wynosi frakcja, której nie da się zrównoleglić. Z prawa Amdahla wynika wtedy teoretyczny sufit: 14,3 razy. Zmierzony wynik przy 16 wątkach to 7,60. Model przewiduje 7,80. Różnica między teorią a pomiarem: 2,6%. Model matematyczny sformułowany w 1967 roku opisuje zachowanie JVM z 2024 roku z dokładnością 97%.

---

## Slajd 10 — Top przyspieszenia (~65 sek)

Na tym slajdzie zebrałem najlepsze i najgorsze wyniki z całego badania — wszystkie przy milionie elementów i 15 wątkach roboczych.

Na górze listy: silnia modulo i szybkie potęgowanie modularne przekraczają 10-krotne przyspieszenie. To zadania czysto obliczeniowe, gdzie przetworzenie każdego elementu wymaga wykonania wielu operacji. Przy takim koszcie elementu narzut uruchomienia wątków staje się praktycznie pomijalny.

Na dole: LinkedList ze współczynnikiem 0,64 i toMap() ze współczynnikiem 0,58 — tu zrównoleglenie aktywnie wydłuża czas działania programu.

I jest w tej tabeli jedno zestawienie, które uważam za szczególnie wymowne: `summingLong()` i prosta suma przez `reduce()` mają identyczny czas sekwencyjny — dokładnie 382 mikrosekundy. Ale przyspieszenie wynosi odpowiednio 14,42 i 4,45. Trzykrotna różnica przy tym samym sekwencyjnym koszcie. Różnica wynika wyłącznie ze sposobu implementacji operacji — nie z ilości pracy do wykonania.

Cały zakres od 0,58 do 14,42 — to jest właśnie odpowiedź na pytanie, po co w ogóle ta praca powstała.

---

## Slajd 11 — I/O-bound (~65 sek)

Osobny, ciekawy przypadek to zadania I/O-bound — operacje, które przez większość czasu nie wykonują obliczeń, tylko czekają: na odpowiedź z bazy danych, z sieci, z dysku.

Domyślna pula Fork/Join ma dokładnie tyle wątków ile logicznych rdzeni CPU — na moim Ryzenie to 15. Dla obliczeń to idealne dopasowanie: każdy rdzeń ma ciągłą pracę do wykonania. Ale przy I/O wątki przez większość czasu stoją bezczynnie i czekają na odpowiedź — pula jest formalnie zajęta, ale faktycznie nie liczy. Nowe zadania muszą czekać na zwolnienie wątku, nawet jeśli procesor świeci pustkami.

Widać to wyraźnie w tabeli. Przy 32 zadaniach symulujących operację sleep(1ms): domyślna pula potrzebuje 31,6 ms — bo 32 zadania musiały przejść przez 15 wątków w dwóch turach. Własna pula skonfigurowana na 32 wątki: zaledwie 15,8 ms — wszystkie zadania wykonują się równocześnie. Przy 128 zadaniach różnica utrzymuje się na poziomie dwukrotnym.

Wniosek: dla zadań I/O warto stworzyć własny ForkJoinPool dopasowany do liczby równoczesnych zadań, a nie do liczby rdzeni. To potwierdza część hipotezy H3.

---

## Slajd 12 — Co wyszło z hipotez (~55 sek)

Krótkie podsumowanie wszystkich sześciu hipotez.

H1 — częściowo potwierdzona. Struktury wskaźnikowe mogą bić tablicowe, ale tylko wtedy gdy cała kolekcja mieści się w cache procesora. Na typowym sprzęcie z mniejszym cache struktury tablicowe wracają na prowadzenie — efekt jest sprzętowy, nie algorytmiczny.

H2 — potwierdzona. Droższy element oznacza niższy próg opłacalności, model N·Q działa. Operacje na Stringu miały nieregularny przebieg — bo garbage collector zakłócał pomiary, co było zgodne z treścią hipotezy.

H3 — częściowo potwierdzona. Zadania CPU skalują dobrze. Degradacja przy I/O jest jednak płynna, a nie skokowa jak zakładałem.

H4 — potwierdzona. Mechanizm kradzieży zadań skutecznie wyrównuje nierówny rozkład kosztów elementów.

H5 — potwierdzona. Błąd w Spliteratorze spowodował 408-krotne spowolnienie przy dużych zbiorach.

H6 — częściowo potwierdzona. Scalanie szkodzi, ale alokacja pamięci i synchronizacja są równie ważne.

---

## Slajd 13 — Wnioski praktyczne (~55 sek)

Na zakończenie cztery wnioski inżynierskie bezpośrednio z pomiarów, które można zastosować w praktyce.

**W1** — zanim sięgniesz po `parallelStream()`, oszacuj rozmiar zbioru i koszt operacji. Dla prostego sumowania granica opłacalności to 12 tysięcy elementów. Poniżej tej wartości wersja sekwencyjna jest szybsza.

**W2** — LinkedList w strumieniu równoległym zawsze traci, bez wyjątku. Wyniki na TreeSet i HashSet silnie zależą od rozmiaru cache L3 — zawsze testuj na docelowym sprzęcie, nie na serwerze deweloperskim.

**W3** — dla zadań I/O stwórz własny ForkJoinPool dopasowany do liczby równoczesnych zadań, a nie do liczby rdzeni. Zysk jest widoczny natychmiast od momentu gdy liczba zadań przekroczy domyślną pulę.

**W4** — wybór operacji terminalnej ma większy wpływ na wynik niż sama decyzja o zrównolegleniu. summingLong() w porównaniu do toMap() to różnica 25 razy. Sprawdź operację terminalną zanim dodasz słowo `parallel`.

---

## Slajd 14 — Dziękuję (~10 sek)

Dziękuję za uwagę, chętnie odpowiem na pytania.

---

## Tabela czasów

| Slajd | Temat | Czas |
|---|---|---|
| 1 | Tytuł | ~30 sek |
| 2 | Motywacja | ~80 sek |
| 3 | Teoria | ~60 sek |
| 4 | Metodyka | ~50 sek |
| 5 | Hipotezy | ~40 sek |
| 6 | Struktury danych | ~90 sek |
| 7 | Spliteratory | ~70 sek |
| 8 | Operacje terminalne | ~60 sek |
| 9 | Próg + Amdahl | ~70 sek |
| 10 | Top przyspieszenia | ~50 sek |
| 11 | I/O-bound | ~60 sek |
| 12 | Mapa hipotez | ~50 sek |
| 13 | Wnioski praktyczne | ~50 sek |
| 14 | Dziękuję | ~10 sek |
| **Suma** | | **~11:00** |

---

## Wskazówki do prezentacji

- Na slajdzie 6 warto chwilę stać przy wykresie i pokazać palcem linię LinkedList — wizualnie robi wrażenie że jest zawsze poniżej progu S=1.
- Na slajdzie 7 możesz powiedzieć "408 razy wolniej" z pauzą — komisja to doceni.
- Slajd 9 ma dwie rzeczy (próg + Amdahl) — mów o progu z lewej, potem płynnie przejdź do "a jak już wiemy że warto, to ile możemy zyskać teoretycznie".
- Hipotezy (slajd 12) możesz przejść szybko — to podsumowanie, nie warto tłumaczyć każdego punktu od nowa.
- Jeśli komisja przerwie i zada pytanie — to dobrze, masz zapas czasu.

---

## Spodziewane pytania komisji — przygotowane odpowiedzi

---

### TEMAT: Aspekt badawczy i literatura

**"Jaki jest aspekt badawczy pracy? Co wnosi nowego?"**

Literatura dotycząca Java Stream API koncentruje się głównie na semantyce i czytelności kodu. Empirycznych pomiarów wydajności w kontekście konkretnych struktur danych i sprzętu jest niewiele — platform Java ciągle się rozwija i artykuły szybko się dezaktualizują. Moja praca wypełnia tę lukę. Jednym z nieoczywistych wyników jest bezpośrednie powiązanie wzorców programistycznych z fizyczną architekturą — cache'em procesora i implementacją puli wątków. To co działa znakomicie na Ryzenie z 96 MB L3 cache może działać trzy razy gorzej na typowym laptopie z 8 MB. Tego nie pokazuje żaden artykuł, który znalazłem.

**"Dlaczego nie zasymulował Pan zadań rozkładem prawdopodobieństwa?"**
*(pytanie prof. Magotta)*

Rozkłady prawdopodobieństwa stosuje się w modelowaniu kolejkowym, gdy zadania "napływają" z zewnątrz w czasie — np. żądania HTTP do serwera. W moim przypadku mamy inny problem: przetwarzamy istniejącą kolekcję, która jest już w pamięci. Nie modelujemy napływu zadań, tylko to co kosztuje podział i przetwarzanie konkretnych elementów. To fundamentalnie różny model — bliższy przetwarzaniu wsadowemu niż szeregowaniu zadań.

---

### TEMAT: JMH i pomiary

**"Dlaczego wyniki są nieregularne? JIT? GC?"**

Tak, to kluczowa trudność pomiaru w środowisku JVM. Dlatego użyłem JMH — framework ten kontroluje dwa główne źródła zakłóceń: rozgrzewanie kompilatora JIT (uruchamia kod wielokrotnie przed pomiarem, żeby JIT zdążył zoptymalizować) i garbage collector (wymusza GC przed każdą iteracją pomiaru). Bez JMH wyniki byłyby niemierzalne w sensie naukowym. Nieregularność widoczna przy operacjach na `String` (hipoteza H2) to właśnie GC — i to jest zgodne z hipotezą, że GC zaburza monotoniczność progu opłacalności.

**"Skąd 30 przebiegów? Dlaczego nie więcej?"**

JMH domyślnie stosuje 5 iteracji rozgrzewania (warmup) i 5 pomiarowych — już to eliminuje jitter JIT. 30 przebiegów zostało dobrane empirycznie: poniżej margines błędu był zbyt duży, powyżej czas benchmarku rósł wielokrotnie bez istotnej poprawy precyzji. Przy 30 przebiegach margines błędu wyniósł poniżej 3,3% dla wszystkich testów — co uznałem za wystarczające do wyciągania wniosków porównawczych.

**"Czy wyniki zależą od wersji Javy? Czy na Javie 11 byłoby inaczej?"**

Możliwe różnice istnieją, bo JIT w każdej wersji JDK jest inny — optymalizacje są stale rozwijane. Użyłem OpenJDK 25, który ma najbardziej dojrzały JIT. Fundamentalne zachowania — podział przez Spliterator, Fork/Join, koszt startowy — są stabilne od Java 8. Konkretne liczby mogą się różnić, ale jakościowe wnioski (LinkedList zawsze traci, summingLong() skaluje lepiej niż toMap()) powinny być niezależne od wersji.

---

### TEMAT: Fork/Join i wątki

**"Co to jest Fork/Join Framework i czym różni się od zwykłego ExecutorService?"**

ExecutorService to pula wątków gdzie każdy wątek ma swoją kolejkę zadań. Gdy wątek skończy, czeka. Fork/Join dodaje mechanizm kradzieży zadań (work-stealing): gdy jeden wątek skończy swoją kolejkę, podkrada zadania z końca kolejki sąsiada. To eliminuje bezczynność przy nierównym rozkładzie pracy. `parallelStream()` używa wspólnego `ForkJoinPool.commonPool()`.

**"Ile wątków ma domyślna pula ForkJoinPool?"**

`Runtime.getRuntime().availableProcessors() - 1`. Na Ryzenie 7 7800X3D z 8 rdzeniami (16 wątków logicznych) to 15 wątków roboczych plus wątek główny który też uczestniczy w obliczeniach — łącznie 16 równoległych strumieni wykonania.

**"Co to jest work-stealing i czy zawsze pomaga?"**

Work-stealing wyrównuje nierówny podział pracy między wątki — gdy jeden wątek ma więcej zadań niż inny, ten drugi "kradnie" mu zadanie z kolejki. Hipoteza H4 potwierdziła, że przy nierównym koszcie elementów przyspieszenie nie spada istotnie — właśnie dzięki temu mechanizmowi. Overhead work-stealingu pojawia się przy bardzo małych zadaniach, ale przy rozsądnym progu N jest pomijalny.

---

### TEMAT: Spliterator

**"Co to jest Spliterator i dlaczego ma znaczenie dla równoległości?"**

Spliterator to interfejs odpowiedzialny za dwa zadania: iterowanie po elementach i dzielenie kolekcji na podzbiory. Przy `parallelStream()` JVM wielokrotnie wywołuje `trySplit()` żeby podzielić dane między wątki. Jeśli ta operacja jest kosztowna (jak w LinkedList — musi przejść do środka listy) albo ma błąd w logice (jak SkipSpliterator), to niszczy całą korzyść z równoległości.

**"Dlaczego SkipSpliterator zdegenerował się do O(N²)?"**

Błąd polegał na nieprawidłowym liczeniu pozycji po każdym podziale — każdy kolejny `trySplit()` przechodził przez coraz więcej elementów żeby znaleźć punkt podziału. Przy N=1000 to niezauważalne. Przy N=100 000 każdy podział kosztował O(N), a podziałów było O(log N) — ale sumarycznie dawało O(N log N) iteracji samego podziału, co przy 15 wątkach multiplikowało się dramatycznie. Stąd 408× wolniej niż JDK.

**"Co dają własne implementacje Spliteratora? Czy to praktyczne?"**

BatchSpliterator pokazuje, że minimalna zmiana w sposobie iteracji — zamiast przetwarzać elementy jeden po jednym, zebrać je w paczki i użyć pętli `for` — daje JIT możliwość wektoryzacji. Efekt: 8% przewagi nad wbudowanym JDK. To praktyczna obserwacja dla każdego kto implementuje własny kolektor lub spliterator. SkipSpliterator to przestroga: błąd w logice podziału jest niewidoczny przy małych zbiorach, katastrofalny przy dużych — argument za testowaniem w 4+ dekadach N.

**"Jakie są charakterystyki Spliteratora (SIZED, ORDERED itd.) i czy mają znaczenie?"**

Spliterator deklaruje charakterystyki zbioru jako flagi bitowe. `SIZED` oznacza że zna z góry liczbę elementów — JVM może wtedy optymalnie podzielić pracę bez zgadywania. `ORDERED` wymusza zachowanie kolejności — co często blokuje pewne optymalizacje równoległe. `SUBSIZED` gwarantuje że fragmenty po `trySplit()` też znają swój rozmiar. Brak `SIZED` zmusza JVM do konserwatywnych decyzji o podziale, co może obniżyć efektywność równoległości.

---

### TEMAT: Struktury danych i wyniki

**"Dlaczego LinkedList jest zawsze wolniejszy w parallel niż sekwencyjnie?"**

Żeby podzielić LinkedList na połowy między wątki, JVM musi przejść od początku do środka listy — to O(N). Koszt tego przejścia rośnie proporcjonalnie z N, pochłaniając cały zysk z równoległości. Przy 15 wątkach trzeba dokonać wielu takich podziałów. ArrayList i long[] mają dostęp losowy O(1), więc podział jest natychmiastowy.

**"Dlaczego TreeSet bije ArrayList na Ryzenie ale nie na Intelu?"**

TreeSet jest strukturą drzewiastą — węzły są porozrzucane po pamięci. Na Ryzenie 7 7800X3D cały zbiór mieścił się w 96 MB L3 cache (3D V-Cache), więc chybienia cache były rzadkie i wątki nie czekały na pamięć. Na Intel i5-10300H z 8 MB L3 cache tego efektu nie ma — węzły są ładowane z wolniejszej pamięci RAM, a ogromna ilość chybień cache eliminuje przewagę struktury. To pokazuje że wyniki mikrobenchmarków silnie zależą od sprzętu.

**"Dlaczego summingLong() ma dużo lepsze przyspieszenie niż proste sum() przy tym samym czasie sekwencyjnym?"**

To jeden z ciekawszych wyników. Oba mają sekwencyjnie ~382 µs, ale przyspieszenie to odpowiednio 14,42× vs 4,45×. Różnica tkwi w implementacji: `summingLong()` używa dedykowanego mechanizmu który zbiera wyniki cząstkowe lokalnie w każdym wątku bez żadnych blokad i alokacji obiektów. Prosta suma `reduce()` generuje obiekty pośrednie (boxing/unboxing) i ma gorsze właściwości dla GC. JIT optymalizuje `summingLong()` agresywniej bo zna jego semantykę.

**"Dlaczego toMap() jest wolniejszy niż sekwencyjnie?"**

`toMap()` buduje współdzieloną mapę między wątkami. Każde wstawienie wymaga synchronizacji — wątki blokują się nawzajem. Przy 15 wątkach narzut synchronizacji i contention na strukturze danych przekracza zysk z równoległości. Wynik: 0,58× czyli aktywne spowolnienie. To klasyczny przykład "false sharing" i lock contention.

---

### TEMAT: Model N·Q i Amdahl

**"Jak wyznaczyłeś próg N=12 000 dla prostego sumowania?"**

Mierzyłem czas `parallelStream()` i `stream()` dla rosnących N (kolejne dekady: 100, 1000, 10 000, 100 000, 1 000 000). Próg opłacalności to N gdzie krzywe się przecinają. Dla prostego sumowania long[] to okolice 12 000 elementów. Dla droższej operacji (test pierwszości) — już 2 000. Wynik jest zgodny z modelem N·Q: Q dla testu pierwszości jest wielokrotnie większe niż dla sumowania, więc iloczyn N·Q przekracza T_startowy przy mniejszym N.

**"Czy prawo Amdahla faktycznie działa dla JVM?"**

Tak, z dokładnością 97%. Zmierzyłem że Fork/Join zawsze ma około 7% sekwencyjnego narzutu (podział, rozesłanie, scalanie) — co z prawa Amdahla daje sufit 14,3×. Przy 16 wątkach zmierzyłem 7,60×, model przewidywał 7,80×. Różnica to 2,6%. Dla modelu z 1967 roku opisującego JVM z 2024 roku — to zaskakująco dobra zgodność.

---

### TEMAT: I/O-bound i pula wątków

**"Kiedy warto użyć własnego ForkJoinPool?"**

Gdy zadania czekają na zewnętrzne zasoby (sieć, dysk, baza danych, sleep). Domyślna pula ma tyle wątków co rdzeni — dla obliczeń idealne, bo wątki nie czekają. Ale przy I/O wątki przez większość czasu stoją bezczynnie. Własna pula z N wątkami dopasowanymi do liczby równoczesnych zadań pozwala faktycznie je nakładać. Z tabeli: przy 32 zadaniach sleep(1ms) własna pula(32) jest 2× szybsza.

**"Czy parallelStream() z własną pulą jest thread-safe?"**

Tak, ale z ograniczeniem: `parallelStream()` zawsze używa `ForkJoinPool.commonPool()` chyba że wywołamy go wewnątrz zadania uruchomionego przez własny ForkJoinPool. Standardowy pattern to `pool.submit(() -> collection.parallelStream()...).get()`. To udokumentowane zachowanie JDK, ale nieoczywiste.

---

### TEMAT: Formalizacja matematyczna i złożoność obliczeniowa

**"Dlaczego nie opisał Pan tych algorytmów formalnie, np. przez złożoność obliczeniową?"**

To fundamentalna trudność środowiska JVM — i właśnie dlatego wybrałem podejście empiryczne. Formalna analiza złożoności zakłada deterministyczny model obliczeniowy: stały koszt operacji, przewidywalne zarządzanie pamięcią, brak zewnętrznych zakłóceń. JVM łamie każde z tych założeń. Kompilator JIT zmienia kod w trakcie działania programu — operacja, która przy pierwszym wywołaniu kosztuje X, po optymalizacji może kosztować X/10. Garbage collector zatrzymuje wszystkie wątki w nieprzewidywalnych momentach. Efekty cache'u zmieniają stały współczynnik w złożoności O tak dramatycznie, że O(log N) TreeSet może być wolniejsze od O(1) ArrayList.

Innymi słowy: złożoność O daje poprawną odpowiedź asymptotycznie, ale inżynierowi potrzebna jest odpowiedź dla konkretnego N na konkretnym sprzęcie. To właśnie dają benchmarki JMH.

**"Ale czy nie dało się przynajmniej zaproponować jakiegoś modelu analitycznego?"**

Model N·Q który stosuję to uproszczony model analityczny. Mówi: równoległość się opłaca gdy N·Q ≫ T_startowy, gdzie T_startowy to mierzony koszt uruchomienia Fork/Join. To wystarczająco proste żeby było praktycznie użyteczne — i wystarczająco precyzyjne, bo empirycznie potwierdziło się dla każdego badanego przypadku. Prawo Amdahla z mierzonym P=0,93 przewidziało rzeczywiste przyspieszenie z dokładnością 97%. Nie jest to formalizm w stylu dowodu twierdzenia, ale jest to model który działa.

Pełna formalizacja wymagałaby modelu uwzględniającego harmonogram GC, politykę JIT i topologię pamięci cache — co jest aktywnym obszarem badań (np. model NUMA-aware performance) i wykracza poza zakres pracy magisterskiej.

**"Co to znaczy że SkipSpliterator ma złożoność O(N²)? Skąd to wynika?"**

Złożoność O(N²) wynika z interakcji dwóch elementów: liczby podziałów i kosztu każdego podziału. Framework Fork/Join przy N elementach i P wątkach wykonuje O(log P) podziałów (bo drzewo podziałów ma głębokość log P). Każdy podział w SkipSpliterator kosztował O(N) bo błędna implementacja za każdym razem iterowała od początku kolekcji. Łącznie: O(N · log P). Ale przy N=100 000 i P=15 te stałe dawały koszt tak duży, że dominował nad faktycznym przetwarzaniem — stąd 408×. Kluczowe: przy N=1000 ten sam błąd dawał tylko ~3× spowolnienie, bo N było małe. Degeneracja O(N²) ujawnia się dopiero w dużej skali.

**"Czy da się udowodnić że BatchSpliterator jest optymalny?"**

Nie w sensie formalnym — i to jest uczciwa odpowiedź. BatchSpliterator jest lepszy od wbudowanego JDK o 8% na konkretnym sprzęcie z konkretną wersją JIT. Nie można tego udowodnić analitycznie, bo zależy od decyzji JIT kompilatora — który widząc pętlę `for` z tablicą, decyduje o wektoryzacji przez SIMD. To optymalizacja architekturalna, nie algorytmiczna. Na procesorze bez AVX2/AVX-512 ten efekt może być mniejszy lub zerowy. Stąd wniosek: zawsze mierz, nie zakładaj.

**"Jak prawo Amdahla ma się do modelu Gustafssona? Który jest lepszy?"**

Prawo Amdahla zakłada stały rozmiar problemu — pytamy "ile szybciej zrobimy tę samą pracę". Model Gustafssona (1988) odwraca pytanie: "ile więcej pracy zrobimy w tym samym czasie". Dla przetwarzania kolekcji właściwy jest Amdahl — kolekcja ma ustaloną liczbę elementów N, chcemy skrócić czas przetwarzania. Gustafsson ma sens dla zadań które naturalnie rosną z liczbą rdzeni — np. rendering gdzie przy więcej rdzeniach renderujemy wyższą rozdzielczość. W mojej pracy zweryfikowałem prawo Amdahla i sprawdziło się z dokładnością 97% — nie badałem modelu Gustafssona, bo nie jest adekwatny do przetwarzania kolekcji.

**"Dlaczego nie zastosował Pan analizy statystycznej wyników — np. testu t-Studenta?"**

JMH dostarcza przedziały ufności dla każdego benchmarku — przy 30 przebiegach i marginesie błędu poniżej 3,3% różnice między porównywanymi konfiguracjami są wielokrotnie większe niż błąd pomiaru. Na przykład różnica między summingLong() (14,42×) a reduce() (4,45×) to 220% — przy marginesie 3,3% formalny test statystyczny nie zmieni konkluzji. Testy t-Studenta są istotne gdy porównywane wyniki są bliskie — a w moich danych dominują różnice rzędów wielkości, nie procenty. Tam gdzie wyniki były zbliżone (np. BatchSpliterator +8% vs JDK), potwierdziłem powtarzalność przez wielokrotne uruchomienie w różnych warunkach systemowych.

**"Ale JIT i GC to przecież też algorytmy — czy nie da się ich opisać formalnie i uwzględnić w modelu?"**

Tak, obydwa mają konkretne algorytmy — i da się je opisać. Pytanie tylko czy taki opis cokolwiek by dał w kontekście tej pracy.

**JIT** działa w kilku etapach:
1. Interpreter wykonuje kod bajtkowy bezpośrednio, licząc wywołania metod i pętle.
2. Po przekroczeniu progu (w OpenJDK: domyślnie 10 000 wywołań) metoda jest kompilowana do kodu maszynowego przez C1 (szybka kompilacja, mało optymalizacji).
3. Przy dalszym użyciu — kompilacja przez C2 (wolna, agresywne optymalizacje: inlining, wektoryzacja, eliminacja martwego kodu, spekulatywna deoptymalizacja).

Można zapisać te progi formalnie, ale problem jest głębszy: C2 podejmuje decyzje spekulatywne na podstawie zebranych danych o typach i wzorcach użycia. Jeśli spekulacja okaże się błędna, deoptymalizuje kod i wraca do interpretera. Stąd zachowanie JIT jest niedeterministyczne zależnie od historii wywołań — nie da się go opisać jako funkcja deterministyczna `f(kod)`.

**GC** (w OpenJDK: G1GC domyślnie) działa też algorytmicznie:
- Heap podzielony na regiony ~1-32 MB.
- Minor GC: ewakuacja regionów Young Generation gdy się zapełnią. Koszt proporcjonalny do *liczby żywych obiektów*, nie do łącznego rozmiaru heapu.
- Major GC (concurrent marking): równoległy algorytm tricolor marking — biały/szary/czarny. Zatrzymuje wszystkie wątki tylko na krótko (initial mark, remark), reszta działa współbieżnie.
- Stop-the-world pauzy są deterministyczne algorytmicznie — ale ich moment jest nieprzewidywalny, bo zależy od tempa alokacji w trakcie wykonania.

Gdybyśmy znali dokładną chwilę każdej GC pauzy i jej czas trwania, moglibyśmy je uwzględnić w modelu. Ale właśnie to jest niemożliwe bez profilowania konkretnego uruchomienia — nie ma wzoru który przewidzi to a priori. JMH rozwiązuje ten problem empirycznie: wymusza GC przed każdym pomiarem i uśrednia 30 przebiegów, żeby pauzy losowo rozłożyły się po iteracjach zamiast trafić tylko w jedną.

Krótka odpowiedź: tak, JIT i GC to algorytmy z możliwą do opisania złożonością. Nie, nie można ich uwzględnić w analitycznym modelu wydajności równoległości, bo ich wpływ na konkretne uruchomienie jest niezdeterministyczny i zależny od historii.

---

### TEMAT: Narzuty pamięciowe i reprezentacja typów w JVM

*(Promotor podrzucił prezentację IBM Research o memory-efficient Java — spodziewaj się pytań z tego obszaru.)*

**"Ile pamięci zajmuje obiekt Integer vs prymityw int?"**

Prymityw `int` zajmuje dokładnie 4 bajty. Obiekt `Integer` na typowej 64-bitowej JVM z CompressedOops zajmuje 16 bajtów — 12 bajtów nagłówka JVM (header z klasą, hashcodem, flagami GC) plus 4 bajty na wartość, plus ewentualne dopełnienie do granicy 8 bajtów. To czterokrotny narzut. Dla kolekcji miliona elementów różnica między `int[]` a `List<Integer>` to kilkadziesiąt megabajtów — i mniejszy cache hit ratio, bo `Integer` obiekty są porozrzucane po pamięci zamiast leżeć pod rząd w tablicy.

**"Dlaczego operacje na Stringach miały nieregularny próg opłacalności (hipoteza H2)?"**

String to jeden z najbardziej pamięciowo kosztownych typów w Javie. 8-znakowy String na 32-bitowej JVM to 64 bajty: 12 bajtów header, 12 bajtów pól bookkeepingowych (offset, length, hashcode), 4 bajty wskaźnik, plus osobny obiekt `char[]` z własnym headerem i danymi. Czyli 75% to narzut reprezentacji, tylko 25% to faktyczne dane. Przy operacjach na Stringach GC musi zarządzać mnóstwem tymczasowych obiektów — co przekłada się na nieprzewidywalne stop-the-world pauzy. Stąd nieregularność progu — nie algorytm się zachowywał niestabilnie, tylko GC zakłócał pomiary.

**"Dlaczego long[] daje lepsze wyniki niż ArrayList<Long> przy równoległym przetwarzaniu?"**

To efekt cache locality i braku boxingu. W `long[]` 1 milion wartości leży pod rząd w pamięci — JVM ładuje je do cache w spójnych blokach po 64 bajty (cache line). Przy `ArrayList<Long>` każdy element to osobny obiekt `Long` (16 bajtów) rozrzucony gdzieś na heapie — `ArrayList` przechowuje tylko tablicę wskaźników do tych obiektów. Przy każdym dostępie do elementu procesor musi wykonać dwa skoki po pamięci zamiast jednego. Na Ryzenie z 96 MB cache ten efekt jest mniejszy (wszystko mieści się w cache), ale na Intelu z 8 MB jest już wyraźnie widoczny. To właśnie ten mechanizm tłumaczy wyniki z hipotezy H1.

**"Co to jest boxing/unboxing i jak wpływa na wydajność strumieni?"**

Boxing to automatyczna konwersja prymitywu (`int`, `long`, `double`) do odpowiadającego mu obiektu (`Integer`, `Long`, `Double`) i z powrotem. Strumień `Stream<Long>` wykonuje boxing przy każdym elemencie. To oznacza: alokację nowego obiektu na heapie, presję na GC, brak lokalności w cache. `LongStream` i `mapToLong()` omijają ten problem — pracują bezpośrednio na prymitywach. To jest właśnie jeden z powodów dlaczego `summingLong()` skaluje się tak dobrze: wewnętrznie używa akumulatora `long` bez boxingu, a każdy wątek ma swój lokalny akumulator.

**"Dlaczego toMap() ma tak złe wyniki równoległe — co się dokładnie dzieje w pamięci?"**

`toMap()` musi budować `HashMap` ze współdzieloną tablicą wewnętrzną. Każde wstawienie to: oblicz hash klucza, znajdź slot w tablicy, sprawdź kolizję, wstaw nowy `Entry` (28-36 bajtów nagłówku per wpis na 32-bit JVM, więcej na 64-bit). Przy równoległym dostępie 15 wątków blokuje się przy każdej operacji — to lock contention. Dodatkowo `HashMap` ma domyślny rozmiar 16 slotów i rośnie przez podwajanie co generuje rehash i kopiowanie tablicy. Efekt łączny: synchronizacja + alokacja + GC pressure = wynik 0,58×. To nie jest problem algorytmu, to problem reprezentacji danych.

**"Czym różni się HashSet od TreeSet z punktu widzenia pamięci i cache'u? Jak to wpływa na równoległość?"**

HashSet wewnętrznie to HashMap — każdy element to osobny `Entry` obiekt z: wskaźnikiem na klucz, wskaźnikiem null (bo HashSet nie przechowuje wartości), wskaźnikiem na następny Entry w kubełku, hashem. Na 32-bit JVM: 28-36 bajtów per wpis narzutu, plus tablica 16 slotów domyślnie. TreeSet to drzewo czerwono-czarne — każdy węzeł to obiekt z: lewym synem, prawym synem, rodzicem, kolorem i wartością. Oba mają słabą lokalność cache bo węzły są porozrzucane po heapie. TreeSet ma też dodatkowy koszt porównywania przy każdym dostępie. Dlaczego mimo to TreeSet osiągał 8,71× na Ryzenie? Bo jego węzły mieściły się całe w 96 MB cache — wtedy cache miss nie rósł z rozmiarze kolekcji i wątki nie czekały na pamięć.

**"Co to jest false sharing i czy mógł wpłynąć na Pana wyniki?"**

False sharing to sytuacja gdy dwa wątki modyfikują różne zmienne, które leżą w tej samej linii cache (64 bajty). Procesor musi wtedy inwalidować cache line u drugiego wątku mimo że dane faktycznie nie były współdzielone — to tzw. ping-pong między rdzeniami. W kontekście `toMap()` każde wstawienie może trafić do tej samej linii cache co inny wątek. W `summingLong()` każdy wątek ma swój prywatny akumulator — żadnego false sharingu. JMH ma mechanizm `@State(Scope.Thread)` który zapobiega false sharingowi w pomiarach. W moich wynikach false sharing może tłumaczyć część degradacji przy `toMap()`, ale dominującym czynnikiem jest lock contention, nie sam false sharing.

**"Jaki jest narzut obiektu Java na 64-bitowej JVM względem 32-bitowej?"**

Na 32-bitowej JVM header obiektu to 12 bajtów (8 mark word + 4 class pointer). Na 64-bitowej bez CompressedOops: 16 bajtów (16 mark word + 8 class pointer). Ale nowoczesne JVM mają domyślnie włączone CompressedOops (dla heapów < ~32 GB), co kompresuje wskaźniki z powrotem do 4 bajtów — header wraca do 12 bajtów. Badanie IBM z 2009 roku pokazuje 40-50% wzrost rozmiaru heapu na 64-bit bez tej optymalizacji. Relevantne dla pracy: OpenJDK 25 ma CompressedOops domyślnie włączone, więc wyniki są miarodajne i nie są zaburzone tym efektem.

---

### TEMAT: Ograniczenia i dalsze badania

**"Jakie są ograniczenia pracy?"**

Kilka. Po pierwsze, wyniki są specyficzne dla sprzętu — szczególnie mocno zależy to od rozmiaru cache L3, co pokazuje porównanie Ryzen vs Intel. Po drugie, JMH benchmarki testują izolowane operacje — w realnej aplikacji inne wątki i GC mogą zachowywać się inaczej. Po trzecie, nie mierzyłem scenariuszy z operacjami stanowymi (stateful lambdas), które mają osobne problemy z wątkobezpieczeństwem.

**"Czy Kotlin coroutines albo virtual threads (Project Loom) zastąpią parallelStream()?"**

To inny poziom abstrakcji. Virtual threads (Java 21+) są głównie dla I/O-bound — zamiast blokować wątek OS, zawieszają coroutine. Nie pomagają przy CPU-bound gdzie wątki faktycznie liczą. `parallelStream()` pozostaje naturalnym wyborem dla przetwarzania kolekcji CPU-bound w Javie. Ciekawym pytaniem badawczym (poza zakresem tej pracy) byłoby porównanie `parallelStream()` z `Flow` w Kotlinie lub `CompletableFuture` przy różnych wzorcach użycia.
