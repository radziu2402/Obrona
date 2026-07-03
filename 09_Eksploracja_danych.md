# Definicja i zadania eksploracji danych

## Czym jest eksploracja danych

Eksploracja danych, z angielskiego Data Mining, to proces automatycznego lub półautomatycznego odkrywania użytecznych wzorców, zależności, anomalii i wiedzy ukrytej w dużych zbiorach danych. Kluczowe w tej definicji są słowa „ukrytej" i „automatycznego" – chodzi o znajdowanie informacji, których człowiek nie odkryłby przez zwykłą analizę, i robienie tego bez ręcznego przeglądania każdego rekordu.

Eksploracja danych jest centralnym etapem szerszego procesu nazywanego KDD – Knowledge Discovery in Databases. KDD zaczyna się od selekcji i preprocessingu danych, przez transformację i normalizację, do właściwego data mining, a kończy się interpretacją odkrytych wzorców i podjęciem decyzji biznesowych.

Zastosowania są ogromne: handel detaliczny używa data mining do analizy koszykowej i rekomendacji, bankowość do oceny ryzyka kredytowego i wykrywania fraudów, medycyna do diagnostyki i predykcji chorób, telekomunikacja do analizy churnu klientów, a cyberbezpieczeństwo do wykrywania intruzji.

## Preprocessing – zanim zacznie się eksploracja

Zanim przejdziemy do właściwych zadań eksploracji, musimy wspomnieć o preprocessingu, bo bez niego żaden algorytm nie da sensownych wyników. Garbage in, garbage out – śmieci na wejściu, śmieci na wyjściu.

Czyszczenie danych polega na obsłudze brakujących wartości – możemy usunąć rekordy z brakami, uzupełnić je medianą lub średnią, albo użyć bardziej zaawansowanych technik imputation opartych na kNN lub modelach wielokrotnego imputowania. Usuwamy duplikaty i obsługujemy wartości odstające – outliers – które mogą być błędami pomiarowymi albo interesującymi anomaliami.

Transformacja danych to normalizacja, czyli skalowanie wartości do zakresu 0-1, albo standaryzacja, czyli przesunięcie do rozkładu o średniej zero i odchyleniu standardowym jeden. To ważne, bo wiele algorytmów jest wrażliwych na skalę – algorytm kNN na przykład będzie zdominowany przez cechę mierzoną w tysiącach, ignorując cechę mierzoną w dziesiątkach.

Encoding, czyli kodowanie zmiennych kategorycznych – płeć, kolor, kraj – na wartości numeryczne przez One-Hot Encoding lub kodowanie porządkowe, jest wymagane przez większość algorytmów.

## Klasyfikacja – uczenie nadzorowane

Klasyfikacja to przypisanie obiektu do jednej z predefiniowanych klas. To zadanie nadzorowane – wymaga zestawu treningowego z etykietami klas.

Drzewo decyzyjne buduje hierarchiczną strukturę reguł if-then. W każdym węźle drzewo pyta o wartość jednej cechy i rozgałęzia się. Algorytmy ID3 i C4.5 wybierają najlepszy podział przez miarę entropii informacyjnej – wybierają cechę, która najbardziej redukuje niepewność. CART używa indeksu Gini. Drzewo jest czytelne dla człowieka, co jest wielką zaletą – można dokładnie prześledzić, dlaczego taka a nie inna decyzja została podjęta. Wadą jest tendencja do overfittingu.

Las losowy, czyli Random Forest, to ensemble wielu drzew decyzyjnych. Każde drzewo uczone jest na losowej próbce danych i losowym podzbiorze cech – to zapewnia różnorodność. Predykcja to głosowanie większości. Las losowy jest znacznie odporniejszy na overfitting niż pojedyncze drzewo.

SVM – Support Vector Machine – szuka hiperpłaszczyzny w przestrzeni cech, która maksymalizuje margines między klasami. Punkty leżące najbliżej granicy decyzji to wektory nośne. Przez zastosowanie funkcji jądra SVM potrafi tworzyć nieliniowe granice decyzji w przestrzeni oryginalnych cech.

Naiwny Bayes stosuje twierdzenie Bayesa przy naiwnym założeniu, że cechy są niezależne warunkowo. Mimo prostoty działa zaskakująco dobrze dla klasyfikacji tekstów.

Jakość klasyfikatora oceniamy przez accuracy – procent poprawnych klasyfikacji – ale to nie wystarczy przy niezbalansowanych klasach. Ważniejsze są precision, recall, F1-score i krzywa ROC z polem AUC.

## Regresja – predykcja wartości ciągłych

Regresja jest podobna do klasyfikacji, ale zamiast klasy przewidujemy wartość ciągłą, na przykład cenę nieruchomości czy prognozę sprzedaży. Regresja liniowa szuka prostej liniowej zależności między cechami a wynikiem. Regularyzacja przez Ridge i Lasso dodaje kary za duże wagi, zapobiegając overfittingowi. Gradient Boosting i XGBoost to dziś najpotężniejsze metody regresji na danych tabelarycznych.

## Klasteryzacja – uczenie nienadzorowane

Klasteryzacja odkrywa naturalne grupowania w danych bez etykiet. To jest uczenie nienadzorowane – nie mamy z góry zdefiniowanych klas.

k-Means jest najprostszy: wybieramy k centroidów, przypisujemy każdy punkt do najbliższego, przesuwamy centroidy do środków przypisanych punktów i powtarzamy do konwergencji. Jest szybki, ale wymaga podania liczby klastrów z góry i zakłada sferyczne kształty klastrów.

DBSCAN – Density-Based Spatial Clustering of Applications with Noise – jest algorytmem gęstościowym. Klaster to gęsty obszar punktów oddzielony od innych obszarów luźnymi punktami. Nie wymaga podania liczby klastrów, odkrywa klastry dowolnych kształtów i automatycznie identyfikuje szum – punkty, które nie należą do żadnego klastra. Wymaga jednak odpowiedniego doboru parametrów epsilon i minPoints.

Klasteryzacja hierarchiczna buduje dendrogram – drzewo połączeń, gdzie możemy wybrać poziom cięcia dla żądanej liczby klastrów. Agglomeracyjna wersja zaczyna od każdego punktu jako oddzielnego klastra i łączy najbliższe pary.

Walidacja klasteryzacji jest trudna, bo nie mamy etykiet. Używamy miar takich jak Silhouette Score, który mierzy jak dobrze każdy punkt należy do swojego klastra w porównaniu z sąsiednimi klastrami.

## Reguły asocjacyjne – analiza koszykowa

Odkrywanie reguł asocjacyjnych polega na znalezieniu zależności między elementami w transakcjach. Klasyczny przykład to analiza koszyka zakupów: jeśli klient kupuje pieluchy, często też kupuje piwo.

Reguła asocjacyjna ma formę X implikuje Y. Oceniamy ją przez trzy miary. Support to odsetek transakcji, w których oba produkty X i Y występują razem – mierzy popularność reguły. Confidence to warunkowe prawdopodobieństwo kupna Y gdy kupiono X – mierzy wiarygodność reguły. Lift to stosunek confidence do marginalnego prawdopodobieństwa Y – wartość powyżej 1 oznacza prawdziwą zależność, a nie przypadek.

Algorytm Apriori korzysta z własności, że jeśli zbiór itemów jest rzadki, żaden jego nadzbiór nie może być częsty. Iteracyjnie generuje kandydatów i przycina tych niespełniających minimalnego support. Jest intuicyjny, ale wymaga wielu przebiegów przez dane.

FP-Growth jest znacznie wydajniejszy. Kompresuje dane do struktury zwanej FP-tree i wydobywa częste wzorce bez generowania kandydatów. Dla dużych zbiorów danych jest znacznie szybszy od Apriori.

## Wykrywanie anomalii

Wykrywanie anomalii identyfikuje rzadkie przypadki odbiegające od normy. Zastosowania to wykrywanie fraudów w transakcjach bankowych, awarie systemów przemysłowych, intruzje sieciowe. Metody statystyczne jak Z-score działają przy rozkładzie normalnym. Isolation Forest buduje losowe drzewa i anomalie – będąc izolowane – potrzebują mniej podziałów do izolacji. Local Outlier Factor mierzy lokalną gęstość punktu w porównaniu z sąsiadami.

## Podsumowanie

Eksploracja danych obejmuje szerokie spektrum zadań: klasyfikację i regresję jako metody nadzorowane, klasteryzację i wykrywanie anomalii jako metody nienadzorowane, reguły asocjacyjne do odkrywania współwystępowania. Każde zadanie wymaga starannego preprocessingu, wyboru odpowiedniego algorytmu i właściwej ewaluacji wyników. Dziś data mining i machine learning są praktycznie synonimami i stanowią fundament inteligentnych systemów decyzyjnych w każdej branży.
