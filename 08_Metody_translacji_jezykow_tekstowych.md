# Metody translacji języków tekstowych

## Wprowadzenie – co to jest translacja języka

Translacja języków tekstowych to proces przekształcenia tekstu napisanego w jednym języku formalnym na tekst w innym języku. Najważniejszym przykładem jest kompilacja – przekształcenie kodu źródłowego w Javie, C++ czy Pythonie na kod maszynowy lub pośredni. Ale te same metody stosujemy wszędzie tam, gdzie mamy język formalny: w bazach danych tłumacząc SQL na plan wykonania, w przeglądarkach analizując HTML i CSS, w narzędziach budujących parsując pliki konfiguracyjne.

Rodzaje translatorów to: kompilator, który generuje kod maszynowy lub bytecode przed uruchomieniem; interpreter, który wykonuje kod bezpośrednio bez generowania pliku wynikowego; transpiler, który tłumaczy z jednego języka wysokiego poziomu na inny – na przykład TypeScript na JavaScript; oraz assembler, przetwarzający czytelny dla człowieka kod asemblera na binarny kod maszynowy.

## Fazy kompilacji

Kompilator nie działa w jednym kroku – przetwarza kod przez serię faz, każda produkując bardziej szczegółową reprezentację.

Pierwsza faza to analiza leksykalna, zwana też tokenizacją. Druga to analiza składniowa, czyli parsowanie. Trzecia to analiza semantyczna. Czwarta to generowanie kodu pośredniego. Piąta to optymalizacja. Szósta to generowanie kodu docelowego.

## Analiza leksykalna – tokenizacja

Lekser, zwany też skanerem, czyta kod źródłowy znak po znaku i grupuje je w tokeny – elementarne jednostki leksykalne języka. Na przykład dla kodu `int x = 42 + y;` lekser wyprodukuje tokeny: słowo kluczowe `int`, identyfikator `x`, operator przypisania `=`, liczba `42`, operator `+`, identyfikator `y`, średnik.

Jak lekser wie, co jest tokenem? Każdy typ tokenu jest zdefiniowany przez wyrażenie regularne. Na przykład identyfikator to litera lub podkreślnik, po którym może wystąpić dowolna liczba liter, cyfr lub podkreślników. Wyrażenia regularne są kompilowane do deterministycznych automatów skończonych – DFA. Automat DFA przetwarza wejście litera po literze i przechodzi między stanami. Osiągnięcie stanu akceptującego oznacza rozpoznanie tokenu.

Narzędzia automatyzujące tworzenie lekserów to lex i flex dla C, JFlex dla Javy, a ANTLR generuje zarówno lekser jak i parser.

## Analiza składniowa – parsowanie

Parser pobiera strumień tokenów i sprawdza, czy są zgodne z gramatyką języka, budując jednocześnie drzewo składniowe.

Gramatyki języków programowania to gramatyki bezkontekstowe, oznaczane CFG. Definiują, jak tokenów można łączyć w większe struktury. Na przykład: wyrażenie E może być E plus T, albo samo T. T może być T razy F, albo samo F. F może być liczbą lub wyrażeniem w nawiasach. Takie reguły zwane produkcjami precyzyjnie opisują składnię języka.

Parser ma za zadanie odtworzyć strukturę hierarchiczną z płaskiego strumienia tokenów. Wynikiem jest albo konkretne drzewo rozbioru zawierające wszystkie elementy gramatyczne, albo AST – Abstract Syntax Tree – czyli uproszczone drzewo zachowujące tylko semantycznie znaczące węzły, bez nawiasów i innych pomocniczych symboli gramatycznych.

Parsery dzielą się na dwie kategorie. Parsery zstępujące, top-down, zaczynają od symbolu startowego i próbują go rozwinąć, by dopasować do wejścia. Rekurencyjny parser zstępujący jest elegancki i łatwy do pisania ręcznie – każdy nieterminal staje się funkcją. ANTLR generuje parsery LL-star, które potrafią patrzeć dowolnie daleko w przód, żeby rozstrzygnąć niejednoznaczności.

Parsery wstępujące, bottom-up, zaczynają od tokenów i redukują je do coraz bardziej ogólnych struktur, aż do symbolu startowego. Algorytm shift-reduce przesuwa tokeny na stos lub redukuje wierzchołek stosu przez odpowiednią produkcję. Parsery LALR(1), generowane przez narzędzia yacc i bison, są bardzo popularne – używa ich wiele klasycznych kompilatorów.

## Analiza semantyczna

Gdy struktura składniowa jest znana, trzeba sprawdzić, czy kod ma sens semantyczny. Analiza semantyczna wykonuje kilka zadań.

Sprawdzanie typów to weryfikacja, czy operacje są wykonywane na zgodnych typach – na przykład nie można dodać stringa do integera w Javie. W językach ze statycznym typowaniem odbywa się to w czasie kompilacji, w dynamicznych – w czasie wykonania.

Tablica symboli to struktura danych gromadząca informacje o wszystkich zadeklarowanych symbolach: zmiennych, funkcjach, klasach. Przy każdym użyciu symbolu kompilator sprawdza tablicę, by upewnić się, że symbol jest zadeklarowany i dostępny w bieżącym zakresie widoczności.

Wiązanie nazw polega na połączeniu każdego użycia identyfikatora z jego deklaracją – to jest kluczowe dla rozumienia zakresu zmiennych, metod wirtualnych i przeciążania.

## Generowanie kodu pośredniego – IR

Po analizie semantycznej kompilatory generują kod pośredni, oznaczany IR, czyli Intermediate Representation. IR jest reprezentacją niezależną od architektury docelowej, wygodną do optymalizacji.

Klasyczną formą IR jest Three-Address Code, gdzie każda instrukcja ma co najwyżej trzy operandy: na przykład `t1 = b + c`. Nowoczesną formą jest SSA – Static Single Assignment – gdzie każda zmienna jest przypisywana dokładnie raz. Gdy zmienna miałaby być przypisana po raz drugi, wprowadza się nową wersję tej zmiennej. SSA dramatycznie ułatwia analizę przepływu danych i wiele optymalizacji.

LLVM IR to potężna, nisko-poziomowa reprezentacja w formie SSA, używana przez kompilatory Clang dla C/C++, Swift, Rust i wiele innych. LLVM stał się de facto standardem backendów kompilatorów.

## Optymalizacje

Mając IR, kompilator wykonuje szereg optymalizacji. Constant folding polega na obliczeniu wyrażeń stałych w czasie kompilacji – `2 + 3` staje się `5` zanim program ruszy. Constant propagation zastępuje zmienne ich wartościami wszędzie, gdzie są znane. Dead code elimination usuwa kod, który nigdy nie zostanie wykonany. Common Subexpression Elimination wykrywa to samo podwyrażenie obliczane wielokrotnie i zastępuje je jednym obliczeniem z zachowanym wynikiem.

Na poziomie pętli kluczową optymalizacją jest przeniesienie niezmiennych obliczeń poza pętlę – Loop Invariant Code Motion. Siłowa redukcja, Strength Reduction, zastępuje kosztowne operacje tańszymi – mnożenie przez potęgę dwójki staje się przesunięciem bitowym.

## Generowanie kodu docelowego i alokacja rejestrów

Ostatnia faza to wygenerowanie instrukcji maszynowych lub bytecode'u. Kluczowym problemem jest alokacja rejestrów – procesory mają ograniczoną liczbę rejestrów, a zmiennych może być znacznie więcej. Problem alokacji rejestrów można sformułować jako kolorowanie grafu: węzłami są zmienne, krawędź łączy zmienne żyjące jednocześnie, a kolorami są rejestry. Zmienne, których nie udało się przydzielić do rejestrów, trafiają na stos – to tzw. spilling.

## JIT – kompilacja w czasie wykonania

Warto wspomnieć o JIT – Just-in-Time Compilation. Zamiast kompilować wszystko przed uruchomieniem, JIT kompiluje kod w trakcie działania programu. JVM używa techniki warstwowej: początkowo interpretuje bytecode, potem identyfikuje gorące fragmenty kodu i kompiluje je agresywnie. Dzięki temu JIT może używać informacji zbieranych w trakcie działania – na przykład wiedząc, jakie typy rzeczywiście pojawiają się w miejscu gdzie deklarowano interface, może wygenerować bardziej optymalny kod niż kompilator AOT. V8 stosuje JIT dla JavaScriptu, CLR .NET dla C#.

## Podsumowanie

Translacja języków tekstowych to wieloetapowy, precyzyjny proces: tokenizacja przez automaty skończone, parsowanie przez gramatyki bezkontekstowe, analiza semantyczna z tablicą symboli i sprawdzaniem typów, generowanie IR, optymalizacje i generowanie kodu docelowego. Narzędzia jak ANTLR, LLVM i Roslyn przenoszą większość tej złożoności na gotowe frameworki. Znajomość tych metod jest niezbędna wszędzie, gdzie przetwarzamy języki formalne – od kompilatorów przez interpretery baz danych po parsery konfiguracji.
