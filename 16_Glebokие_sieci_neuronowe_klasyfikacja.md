# Zastosowanie głęboko uczonych sztucznych sieci neuronowych w klasyfikacji i grupowaniu

## Czym jest głębokie uczenie i dlaczego jest przełomowe

Głębokie uczenie, z angielskiego Deep Learning, to gałąź uczenia maszynowego opierająca się na sieciach neuronowych z wieloma warstwami ukrytymi – stąd słowo „głębokie". Przełom polega na tym, że głębokie sieci same uczą się reprezentacji danych – automatycznie odkrywają cechy, których człowiek nawet nie byłby w stanie zdefiniować ręcznie.

W klasycznym uczeniu maszynowym inżynier danych ręcznie projektował cechy wejściowe – na przykład do klasyfikacji e-maili wyciągał ręcznie liczbę słów kluczowych, długość e-maila, częstotliwość wielkich liter. Dopiero na tych cechach uczył model. W głębokim uczeniu model sam, na surowych danych, uczy się hierarchii reprezentacji: w przypadku obrazu niższe warstwy wykrywają krawędzie i kolory, środkowe kształty i tekstury, wyższe całe obiekty.

Praktycznym dowodem siły tego podejścia był rok 2012, kiedy AlexNet wygrał konkurs ImageNet z top-5 error rate 15.3%, podczas gdy poprzedni rekordzista osiągał 26.2%. Od tamtej chwili głębokie uczenie zdominowało rozpoznawanie obrazów, przetwornie języka naturalnego, syntezę mowy i wiele innych dziedzin.

## Podstawy – neurony, warstwy, propagacja wsteczna

Pojedynczy neuron oblicza ważoną sumę wejść, dodaje bias i przepuszcza przez funkcję aktywacji. Funkcja aktywacji wprowadza nieliniowość bez której sieć, niezależnie od głębokości, byłaby równoważna jednej warstwie liniowej.

Kluczową funkcją aktywacji we współczesnych sieciach jest ReLU – Rectified Linear Unit. Jest to po prostu maksimum z zera i wartości wejściowej. Dla wartości ujemnych zwraca zero, dla dodatnich przepuszcza bez zmian. Jest prosta, szybka i nie ma problemu zanikania gradientu dla wartości dodatnich, co czyni ją domyślnym wyborem dla warstw ukrytych.

Na wyjściu sieci klasyfikacyjnej stosuje się softmax – funkcję, która normalizuje wektor wynikowy tak, żeby wszystkie wartości sumowały się do jedności i każda leżała między zerem a jedynością. Wynikowy wektor interpretowany jest jako rozkład prawdopodobieństwa nad klasami.

Uczenie sieci odbywa się przez wsteczną propagację błędu. Forward pass: dane wejściowe przechodzą przez sieć i generują predykcję. Obliczana jest wartość funkcji kosztu – na przykład cross-entropy dla klasyfikacji – mierząca różnicę między predykcją a prawdziwą etykietą. Backward pass: przez regułę łańcuchową z rachunku różniczkowego obliczane są gradienty funkcji kosztu względem każdego parametru sieci. Optymalizator aktualizuje wagi w kierunku spadku gradientu.

Najpopularniejszym optymalizatorem jest Adam – Adaptive Moment Estimation. Adaptuje stopę uczenia dla każdego parametru osobno, na podstawie pierwszego i drugiego momentu gradientów. Działa świetnie dla większości problemów bez konieczności ręcznego doboru stopy uczenia.

## CNN – sieci splotowe do klasyfikacji obrazów

CNN – Convolutional Neural Networks – są dedykowane do przetwarzania danych siatkowych, czyli obrazów i wideo.

Kluczowa operacja to splot – filter o rozmiarze na przykład 3 na 3 piksele przesuwa się po obrazie. W każdej pozycji oblicza iloczyn skalarny wartości pikseli z wagami filtru. Wynikowa mapa cech wskazuje, gdzie w obrazie wykryto wzorzec, którego szuka dany filtr. Sieć uczy się dziesiątek lub setek różnych filtrów w każdej warstwie. Niższe warstwy uczą się prostych wzorców jak krawędzie poziome, pionowe i ukośne. Wyższe warstwy kombinują te proste wzorce w coraz bardziej złożone reprezentacje.

Pooling, najczęściej Max Pooling, redukuje przestrzenną rozdzielczość map cech biorąc maksymalną wartość z okna. Zmniejsza liczbę parametrów, przyspiesza obliczenia i dodaje translacyjną niezmienność – obiekt wykryty w różnych miejscach obrazu daje podobne aktywacje.

Przełomową architekturą był ResNet – Residual Network – z 2015 roku. Przy próbie trenowania bardzo głębokich sieci pojawia się problem zanikania gradientu – gradienty stają się tak małe przy propagacji wstecznej przez wiele warstw, że wagi przestają się uczyć. ResNet rozwiązuje to przez skip connections – połączenia skrótowe, które przekazują aktywacje kilka warstw dalej, dodając je do aktywacji po transformacji. Formalnie zamiast uczyć funkcji H(x), sieć uczy się rezydualnej funkcji F(x) = H(x) - x. ResNet umożliwił trenowanie sieci o setkach warstw.

Inne ważne architektury: VGGNet od Oxford, czysta i głęboka sieć z małymi filtrami 3 na 3, używana jako baseline. Inception modularyzuje obliczenia przez bloki wykonujące sploty różnych rozmiarów równolegle. MobileNet używa depthwise separable convolutions do efektywnych sieci na urządzenia mobilne. EfficientNet systematycznie skaluje szerokość, głębokość i rozdzielczość sieci.

Transfer learning to technika, bez której wiele zastosowań byłoby niemożliwych przy ograniczonych danych. Zamiast uczyć od zera na milionach obrazów, bierzemy sieć wstępnie wytrenowaną na ImageNet – która już nauczyła się ogólnych reprezentacji wizualnych – zastępujemy ostatnią warstwę nowym klasyfikatorem i dostrajamy na naszych danych. Nawet z kilkuset przykładami można osiągnąć doskonałe wyniki.

## Klasyfikacja w zastosowaniach praktycznych

CNN są dziś używane w diagnostyce medycznej – sieci ResNet i EfficientNet osiągają dokładność lekarzy-specjalistów przy wykrywaniu raka z zdjęć rentgenowskich i MRI. Rozpoznawanie twarzy – DeepFace od Facebook i FaceNet od Google – osiąga ponad 99% dokładności na dużych bazach danych. YOLO – You Only Look Once – to architektura do wykrywania obiektów w czasie rzeczywistym, używana w systemach autonomicznej jazdy. Inspekcja przemysłowa używa CNN do automatycznego wykrywania defektów na liniach produkcyjnych.

Do klasyfikacji tekstu i sekwencji używane są Transformery. BERT – Bidirectional Encoder Representations from Transformers – uczy się reprezentacji tekstu przez dwukierunkowy mechanizm self-attention. Dostrojony na konkretnym zadaniu osiąga świetne wyniki w klasyfikacji sentymentu, kategoryzacji dokumentów, wykrywaniu spamu, analizie opinii produktowych.

## Deep Clustering – głęboka klasteryzacja

Klasteryzacja nieustrukturyzowanych danych wysokowymiarowych jest trudna przy klasycznych metodach jak k-Means, bo przestrzeń pikseli czy surowego tekstu jest zbyt złożona. Tu z pomocą przychodzą autoenkodery.

Autoenkoder to sieć neuronowa z symetryczną architekturą. Enkoder kompresuje dane do niskowymiarowego kodu latentnego – bottleneck. Dekoder rekonstruuje oryginalne dane z kodu. Sieć jest trenowana przez minimalizację błędu rekonstrukcji. Po treningu enkoder nauczył się kompaktowej reprezentacji danych, uwzględniającej ich strukturę.

DEC – Deep Embedded Clustering – z 2016 roku to przełomowa metoda głębokiej klasteryzacji. Najpierw trenuje autoenkoder do nauki reprezentacji. Inicjalizuje centroidy przez k-Means na przestrzeni latentnej. Następnie równocześnie optymalizuje przypisanie do klastrów i reprezentacje. Miękkie przypisanie przez rozkład t-Studenta – wzorując się na t-SNE – mówi nam, z jakim prawdopodobieństwem dany punkt należy do każdego klastra.

Nowoczesne podejście to contrastive learning. SimCLR i MoCo uczą sieci, żeby podobne obrazy – różne augmentacje tego samego obrazu – miały podobne reprezentacje, a niepodobne obrazy – różne reprezentacje. Uczą się tego bez etykiet. Wynikowe embeddingi są świetnymi reprezentacjami do klasteryzacji. Metoda SCAN używa tych reprezentacji do uczenia klastrów semantycznych.

## Regularyzacja i zapobieganie overfittingowi

Głębokie sieci mają miliony parametrów i bez regularyzacji uczą się na pamięć danych treningowych, nie generalizując. Dropout podczas treningu losowo zeruje procent neuronów, zmuszając sieć do uczenia się redundantnych reprezentacji. Batch Normalization normalizuje aktywacje wewnątrz mini-batcha, co stabilizuje i przyspiesza trening. Data Augmentation losowo transformuje obrazy podczas treningu – obroty, przycięcia, odbicia lustrzane, zmiany jasności – co sztucznie powiększa zbiór treningowy i poprawia generalizację.

## Narzędzia

PyTorch od Meta jest dziś standardem w badaniach naukowych dzięki dynamicznemu grafowi obliczeń i intuicyjnemu API. TensorFlow od Google dominuje w zastosowaniach produkcyjnych, z bogatym ekosystemem od mobile przez serwery po Kubernetes. Keras to wysokopoziomowe API wbudowane w TensorFlow. Hugging Face stał się platformą modeli dla NLP i wizji, hostując tysiące pretrenowanych modeli dostępnych przez kilka linii kodu.

## Podsumowanie

Głębokie sieci neuronowe zrewolucjonizowały zarówno klasyfikację jak i grupowanie. W klasyfikacji CNN osiągają nadludzką dokładność w rozpoznawaniu obrazów, Transformery dominują w przetwarzaniu tekstu. W klasteryzacji autoenkodery i metody contrastive learning uczą bogatych reprezentacji, umożliwiając sensowne grupowanie niestrukturyzowanych danych. Transfer learning i pretrenowane modele sprawiają, że dziś nawet małe zespoły mogą osiągać state-of-the-art wyniki na specjalistycznych danych, bez trenowania od zera na miliardach przykładów.
