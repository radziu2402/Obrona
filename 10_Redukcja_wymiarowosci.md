# Cel i metody redukcji wymiarowości danych masywnych

## Problem i motywacja – klątwa wymiarowości

W analizie danych wymiarowość to liczba cech, czyli atrybutów, opisujących każdą próbkę. Nowoczesne zbiory danych często mają setki, tysiące, a nawet miliony wymiarów – zdjęcie o rozdzielczości 1000 na 1000 pikseli to milion cech, analiza genomiczna może mieć dziesiątki tysięcy cech dla każdego pacjenta.

Przy wzroście liczby wymiarów pojawiają się fundamentalne problemy, które zbiorowo nazywamy klątwą wymiarowości. Po pierwsze, dane stają się rzadkie – żeby zachować tę samą gęstość próbkowania, potrzeba eksponencjalnie więcej próbek przy każdym dodatkowym wymiarze. Po drugie, odległości tracą sens – w bardzo wysokich wymiarach wszystkie punkty stają się podobnie odległe od siebie, co psuje algorytmy opierające się na podobieństwie, jak kNN. Po trzecie, rośnie ryzyko overfittingu – modele uczą się szumu zamiast sygnału. Po czwarte, zwiększają się koszty obliczeniowe.

Cele redukcji wymiarowości są więc: poprawa jakości i wydajności modeli, wizualizacja danych wysokowymiarowych w 2D lub 3D, kompresja danych i usuwanie redundancji.

Wyróżniamy dwa główne podejścia: selekcję cech, która wybiera podzbiór oryginalnych cech bez ich modyfikowania, oraz ekstrakcję cech, która tworzy nowe cechy jako kombinacje oryginalnych.

## Selekcja cech

Selekcja cech dzieli się na trzy kategorie metodologiczne.

Metody filtrujące, zwane Filter Methods, oceniają cechy niezależnie od konkretnego modelu, na podstawie statystyk. Variance Threshold usuwa cechy, które prawie się nie zmieniają – mają małą wariancję – bo nie niosą informacji. Korelacja Pearsona identyfikuje cechy silnie skorelowane ze sobą – wystarczy zachować jedną. Test chi-kwadrat mierzy zależność między cechą kategoryczną a etykietą klasy. Mutual Information mierzy informację wzajemną między cechą a etykietą. Metody filtrujące są szybkie, ale nie uwzględniają interakcji między cechami.

Metody opakowujące, zwane Wrapper Methods, używają modelu jako wyroczni do oceny podzbiorów cech. RFE – Recursive Feature Elimination – iteracyjnie usuwa cechę, która po usunięciu najmniej pogarsza wynik modelu. Forward Selection dodaje cechy jedną po drugiej, wybierając tę, która najbardziej poprawia model. Backward Elimination działa odwrotnie. Te metody są dokładne, ale bardzo kosztowne obliczeniowo, bo wymagają wielu treningów modelu.

Metody wbudowane, Embedded Methods, wykonują selekcję cech jako część procesu uczenia. Regularyzacja Lasso, czyli L1, dodaje do funkcji kosztu karę proporcjonalną do sumy wartości bezwzględnych wag modelu. Matematycznie prowadzi to do tego, że wagi wielu cech stają się dokładnie zerem, co de facto wyklucza je z modelu. To eleganckie i naturalne połączenie selekcji z uczeniem.

## PCA – Principal Component Analysis

PCA to zdecydowanie najważniejsza i najpowszechniejsza metoda liniowej ekstrakcji cech. Pomysł jest genialny w swojej prostocie: szukamy nowego układu współrzędnych, w którym dane mają maksymalną wariancję.

Działanie PCA można opisać tak: wyobraźmy sobie chmurę punktów w przestrzeni wielowymiarowej. PCA szuka prostej, wzdłuż której rzuty tych punktów mają największy rozrzut – największą wariancję. To jest pierwsza główna składowa, PC1. Potem szuka prostej prostopadłej do PC1, która ma największą wariancję wśród wszystkich prostych prostopadłych do PC1 – to PC2. I tak dalej.

Matematycznie PCA sprowadza się do wyznaczenia wektorów własnych macierzy kowariancji danych. Wartości własne mówią, ile wariancji wyjaśnia każda główna składowa. Wybieramy k pierwszych składowych wyjaśniających wystarczająco dużo wariancji – zazwyczaj 95%. Scree plot to wykres wartości własnych, który pomaga wybrać odpowiednie k.

PCA ma kilka kluczowych właściwości. Jest nienadzorowane – nie używa etykiet. Wynikowe składowe są ortogonalne – wzajemnie niezależne. Redukuje redundancję przez usunięcie skorelowanych cech. Działa jednak tylko dla zależności liniowych – jeśli dane leżą na nieliniowej rozmaitości, PCA może słabo je odzwierciedlić.

Zastosowania PCA to m.in. kompresja obrazów, preprocessing przed klasyfikacją i wizualizacja danych wysokowymiarowych przez rzutowanie do 2-3 wymiarów.

## LDA – Linear Discriminant Analysis

LDA to nadzorowana odpowiedź na PCA. Zamiast maksymalizować całkowitą wariancję, LDA szuka projekcji maksymalizującej stosunek wariancji między klasami do wariancji wewnątrz klas. Innymi słowy, chce by klasy były od siebie jak najdalej, a jednocześnie zwarte wewnętrznie. LDA daje co najwyżej tyle wymiarów ile jest klas minus jeden, bo to wynikowa przestrzeń rozróżniania klas.

## SVD i jej zastosowania

SVD – Singular Value Decomposition – to uogólnienie PCA. Rozkłada macierz danych na trzy macierze U, Sigma i V transponowane. Wartości osobliwe w Sigma odpowiadają wariancji wyjaśnionej przez poszczególne kierunki.

SVD jest fundamentem Latent Semantic Analysis w przetwarzaniu języka – macierz term-document jest rozkładana przez SVD, co odkrywa ukryte tematy w kolekcji dokumentów. Systemy rekomendacyjne collaborative filtering używają SVD lub jego wariantów do faktorizacji macierzy użytkownik-film.

## t-SNE – wizualizacja nieliniowa

t-SNE – t-Distributed Stochastic Neighbor Embedding – to nowoczesna, nieliniowa metoda służąca przede wszystkim do wizualizacji danych wysokowymiarowych w przestrzeni 2D lub 3D.

Kluczowa idea t-SNE polega na tym, że podobieństwa między punktami w oryginalnej przestrzeni są modelowane przez rozkład Gaussa – pary podobnych punktów mają wysokie prawdopodobieństwo. W przestrzeni 2D podobieństwa są modelowane przez rozkład t-Studenta, który ma ciężkie ogony. Algorytm minimalizuje rozbieżność KL między tymi dwoma rozkładami.

Dlaczego t-Student zamiast Gaussa w 2D? Bo t-Student ma cięższe ogony, co zapobiega efektowi zatłoczenia – nie ma tendencji do ściągania wszystkiego do środka. Dzięki temu klastry w wizualizacji t-SNE są czytelnie oddzielone.

Wadami t-SNE są: stochastyczność – każde uruchomienie daje nieco inny wynik; wysoki koszt obliczeniowy dla dużych zbiorów; słabe zachowanie globalnej struktury – odległości między klastrami w wizualizacji nie są proporcjonalne do odległości w oryginalnej przestrzeni. Dlatego t-SNE nadaje się wyłącznie do wizualizacji, a nie jako preprocessing dla modeli klasyfikacyjnych.

## UMAP – szybsza i lepsza alternatywa

UMAP – Uniform Manifold Approximation and Projection – jest nowocześniejszą alternatywą dla t-SNE, opracowaną w 2018 roku. Jest oparty na teorii rozmaitości Riemannowskich i topologii algebraicznej. Praktyczne zalety UMAP to znacznie szybszy czas działania, lepsze zachowanie globalnej struktury danych, możliwość redukcji do więcej niż 2-3 wymiarów i możliwość transformacji nowych danych na istniejący embedding. UMAP jest dziś preferowaną metodą do wizualizacji i coraz częściej jako preprocessing dla modeli ML.

## Autoenkodery do uczenia reprezentacji

Autoenkoder to sieć neuronowa z architekturą klepsydry. Enkoder kompresuje dane wejściowe do niskowymiarowej reprezentacji zwanej kodem latentnym lub bottleneck. Dekoder rekonstruuje oryginalne dane z kodu latentnego. Sieć jest trenowana przez minimalizację błędu rekonstrukcji. Po treningu enkoder może być używany jako ekstraktor cech, a kod latentny jako zredukowana reprezentacja.

Autoenkodery są nieliniowe, bo składają się z wielu warstw z nieliniowymi aktywacjami. Mogą wykryć nieliniowe zależności, których PCA nie dostrzeże. Variational Autoencoder to wersja probabilistyczna, gdzie kod latentny reprezentuje rozkład normalny, co umożliwia generowanie nowych próbek.

## Metody skalowalne dla Big Data

Przy milionach próbek standardowe PCA jest zbyt wolne, bo wymaga dekompozycji całej macierzy. Incremental PCA przetwarza dane mini-batchami, nie wymagając całego zbioru w pamięci. Randomized PCA używa aproksymacji macierzy przez losowe projekcje, co jest znacznie szybsze dla dużych macierzy. Apache Spark MLlib implementuje rozproszone SVD i PCA działające na klastrach.

## Podsumowanie

Redukcja wymiarowości jest niezbędnym narzędziem w analizie danych masywnych. Wybór metody zależy od celu: PCA i LDA jako liniowe metody do preprocessingu przed modelami ML, selekcja cech gdy ważna jest interpretowalność, t-SNE i UMAP do wizualizacji, autoenkodery do uczenia głębokiej reprezentacji. W erze big data kluczowa jest skalowalność – randomized PCA i UMAP radzą sobie z milionami punktów. Redukcja wymiarowości nie jest celem samym w sobie, lecz narzędziem pozwalającym innym algorytmom działać skuteczniej.
