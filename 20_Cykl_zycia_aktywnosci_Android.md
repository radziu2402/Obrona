# Cykl życia aktywności oraz podstawowe elementy architektoniczne w złożonej aplikacji Android

## Czym jest Activity i dlaczego cykl życia jest ważny

Android to system operacyjny oparty na Linuksie, zarządzający zasobami urządzenia mobilnego. Aplikacje Androida budowane są z komponentów, z których najważniejszym jest Activity.

Activity reprezentuje jeden ekran z interfejsem użytkownika. Gdy otwierasz aplikację Gmail, widzisz Activity listy wiadomości. Gdy otwierasz konkretną wiadomość, otwiera się nowe Activity z jej treścią. Gdy piszesz wiadomość, kolejne Activity z edytorem.

Dlaczego cykl życia jest tak ważny? Bo Android działa na urządzeniach z ograniczoną pamięcią. System operacyjny może zniszczyć Activity w tle, żeby zwolnić pamięć. Użytkownik może obrócić telefon, co powoduje odtworzenie Activity od zera. Może nadejść połączenie telefoniczne. Cykl życia to mechanizm, przez który system informuje Activity o swoim stanie i daje możliwość zareagowania. Programista, który nie rozumie cyklu życia, pisze aplikacje tracące dane, zużywające baterię i crashujące.

## Cykl życia Activity – siedem callbacków

System zarządza cyklem życia Activity przez wywołania zwrotne, czyli callbacki. Programista nadpisuje te metody, żeby wykonać odpowiednie działania w odpowiednim momencie.

onCreate jest wywoływana gdy Activity jest tworzona po raz pierwszy. To tu należy inflować layout, inicjować ViewModel, ustawiać nasłuchiwacze zdarzeń. Przyjmuje Bundle savedInstanceState – obiekt z poprzednio zapisanym stanem, który nie jest nullem jeśli Activity jest odtwarzana po rotacji lub zabiciu przez system. Tutaj wywołujemy setContentView przekazując plik layoutu XML lub w nowym podejściu ustawiamy Compose content.

onStart jest wywoływana gdy Activity staje się widoczna dla użytkownika, ale jeszcze nie jest interaktywna. To moment do rejestrowania odbiorców broadcastów.

onResume jest wywoływana gdy Activity jest na pierwszym planie i gotowa do interakcji z użytkownikiem. To jest stan, w którym Activity działa. Tu uruchamiamy kamerę, animacje, lokalizację GPS – zasoby wymagające bycia na pierwszym planie.

onPause jest wywoływana gdy Activity traci fokus – gdy pojawia się dialog, gdy inna Activity się otwiera, gdy użytkownik przechodzi do innej aplikacji. Ważne: jest to krótki callback, nie należy tu wykonywać długich operacji. To miejsce na zapis nieza zapisanych danych, zatrzymanie kamery i animacji. Nie jest gwarantowane, że onStop zostanie wywołana po onPause – system może zabić proces bezpośrednio.

onStop jest wywoływana gdy Activity jest całkowicie niewidoczna. Tu zatrzymujemy synchronizację, zwalniamy zasoby, zapisujemy stan do bazy danych.

onRestart jest wywoływana gdy Activity wraca ze stanu STOPPED do widoczności. Poprzedza onStart.

onDestroy jest wywoływana gdy Activity jest niszczona. Może to nastąpić przez wywołanie finish(), przez rotację ekranu lub przez system zabijający proces. To ostatnie miejsce na zwolnienie wszelkich zasobów. Ważne: po Androidzie 4.2 ViewModel przeżywa rotację ekranu – jest niszczony dopiero gdy Activity kończy się definitywnie.

Możemy zapamiętać ten cykl jako: Created → Started → Resumed → [działanie] → Paused → Stopped → Destroyed. I odwrotnie przy wznawianiu: Started → Resumed.

## Problem rotacji ekranu i zachowanie stanu

Rotacja ekranu to jeden z najczęstszych problemów w Androidzie. System niszczy i odtwarza Activity przy każdej zmianie konfiguracji – rotacji, zmianie języka, zmianie rozmiaru okna. Bez odpowiedniego zarządzania stanem aplikacja traci dane wpisane przez użytkownika.

Pierwszym mechanizmem jest onSaveInstanceState. Gdy system chce zniszczyć Activity, wywołuje tę metodę i przekazuje Bundle, do którego można zapisać małe dane – tekst pola formularza, pozycję scrollowania. Przy odtworzeniu ten Bundle trafia do onCreate. Mechanizm ten nadaje się dla małych danych UI.

Dla danych biznesowych i dłuższych operacji właściwym rozwiązaniem jest ViewModel. ViewModel jest przywiązany do cyklu życia w sposób, który pozwala mu przeżyć rotację. Gdy Activity jest niszczona przez rotację i odtwarzana, dostaje ten sam egzemplarz ViewModelu. ViewModel jest niszczony dopiero gdy Activity definitywnie kończy swoje życie. To jest właściwe miejsce na dane, zapytania sieciowe i logikę UI.

## Fragment i jego cykl życia

Fragment to modularna część UI działająca wewnątrz Activity. Pozwala na budowanie elastycznych interfejsów – na tablecie można wyświetlić listę i szczegóły obok siebie w jednej Activity przez dwa Fragmenty, a na telefonie sekwencyjnie.

Fragment ma własny cykl życia powiązany z cyklem Activity. Dodatkowe callbacki to onAttach gdy Fragment jest wiązany z Activity, onCreateView gdzie Fragment influje swój layout, onViewCreated po utworzeniu widoku – tu należy inicjować UI, oraz onDestroyView gdy widok jest niszczony, ale Fragment może wciąż istnieć w back stacku.

Navigation Component z biblioteki Jetpack to nowoczesny sposób zarządzania nawigacją między Fragmentami. Definiuje się graficznie graf nawigacji w pliku XML lub przez Kotlin DSL, gdzie węzły to Fragmenty a krawędzie to możliwe przejścia. NavController zarządza back stackiem, animacjami i przekazywaniem argumentów. To standaryzuje nawigację i eliminuje ręczne FragmentTransaction.

## Architektura złożonej aplikacji – MVVM i Clean Architecture

Bez dobrej architektury Android prowadzi do "God Activity" – jednej klasy zawierającej logikę UI, biznesową, sieciową i bazodanową razem. Taki kod jest niemożliwy do testowania i utrzymania.

Google oficjalnie rekomenduje MVVM – Model-View-ViewModel – z podziałem na warstwy.

Warstwa UI to Activity lub Fragment. Jest odpowiedzialna wyłącznie za wyświetlanie danych i przekazywanie akcji użytkownika do ViewModelu. Obserwuje StateFlow lub LiveData z ViewModelu i aktualizuje UI gdy dane się zmieniają. Nie zawiera żadnej logiki biznesowej.

ViewModel jest pośrednikiem między warstwą UI a resztą systemu. Przechowuje stan UI – dane do wyświetlenia. Zawiera logikę prezentacyjną – transformacje danych na potrzeby UI. Wywołuje Use Cases lub Repository. Używa viewModelScope do uruchamiania korutyn, które są automatycznie anulowane gdy ViewModel jest niszczony.

Warstwa domeny zawiera Use Cases albo Interactors – klasy reprezentujące pojedyncze operacje biznesowe. GetUserProfileUseCase, PlaceOrderUseCase. Są niezależne od Androida i w pełni testowalne. Warstwa domeny jest opcjonalna w prostych aplikacjach, niezbędna w złożonych.

Warstwa danych to Repository – interfejs abstrakcji dla źródeł danych. Repository ukrywa przed resztą aplikacji, skąd pochodzą dane – czy z API przez Retrofit, z lokalnej bazy Room, czy z cache. Implementacja decyduje o strategii: najpierw sieć, fallback do cache, albo najpierw cache z odświeżeniem w tle.

## Kluczowe biblioteki Jetpack

Room jest oficjalną biblioteką ORM dla SQLite na Androidzie. Encje annotowane @Entity odpowiadają tabelom. DAO – Data Access Object – to interfejs z metodami annotowanymi @Query, @Insert, @Update, @Delete. Room generuje implementację w czasie kompilacji i obsługuje Flow oraz suspend functions dla asynchroniczności.

Retrofit to de facto standard dla HTTP w Androidzie. Definiujesz interfejs z adnotacjami opisującymi endpoint, metodę HTTP i parametry. Retrofit generuje implementację. W połączeniu z Gson lub Moshi automatycznie deserializuje JSON do klas Kotlin.

Hilt to biblioteka Dependency Injection oparta na Dagger, oficjalnie rekomendowana przez Google. Zamiast ręcznie tworzyć instancje i przekazywać zależności, Hilt wstrzykuje je automatycznie. ViewModel z wstrzykniętym Repository przez konstruktor jest w pełni testowalny – w testach można wstrzyknąć mock.

WorkManager pozwala na planowanie zadań w tle z gwarancją wykonania nawet po restarcie urządzenia. Zadania definiuje się jako Worker, można dodać ograniczenia – na przykład wykonaj tylko gdy jest połączenie z internetem. Świetny do synchronizacji, backupu i uploadów.

## Jetpack Compose – nowoczesne UI

Compose zmienia paradygmat tworzenia UI z imperatywnego na deklaratywny. Zamiast znajdowania widoków przez ID i imperatywnego zmieniania ich właściwości, opisujesz co chcesz wyświetlić na podstawie stanu. Gdy stan się zmienia, Compose automatycznie rekomponuje – przerysowuje – zmodyfikowane części UI.

Podstawowa jednostka Compose to Composable – funkcja z adnotacją @Composable. Composable opisuje fragment UI. Może zawierać inne Composable, tworząc hierarchię. remember zapamiętuje wartość między rekomponycjami. collectAsState konwertuje StateFlow na stan obserwowany przez Compose.

Material Design 3 jest w pełni dostępny przez gotowe Composable: Scaffold, TopAppBar, BottomNavigation, Card, Button, TextField.

## Asynchroniczność z Coroutines

Kotlin Coroutines to mechanizm asynchroniczności zastępujący callbacki i RxJava. Suspend functions to funkcje, które mogą być zawieszone bez blokowania wątku. viewModelScope.launch uruchamia korutynę w scope ViewModelu. withContext(Dispatchers.IO) wykonuje blok kodu na puli wątków IO bez blokowania wątku głównego. Automatyczne anulowanie następuje przy zniszczeniu ViewModelu – nie trzeba ręcznie zarządzać lifecycle korutyn.

## Podsumowanie

Cykl życia Activity to fundament Androida: onCreate inicjalizuje, onStart widoczność, onResume interaktywność, onPause utrata focusu, onStop niewidoczność, onDestroy zniszczenie. ViewModel przeżywa rotację i jest właściwym miejscem na logikę. Złożona aplikacja stosuje MVVM z warstwami UI, ViewModel, Domain i Data. Biblioteki Jetpack – Room, Retrofit, Hilt, Navigation, WorkManager, Compose – tworzą kompletny, nowoczesny ekosystem. Kotlin Coroutines zapewniają elegancką asynchroniczność. Razem te elementy pozwalają budować aplikacje, które są solidne, testowalne, utrzymywalne i dostarczają świetne doświadczenie użytkownika.
