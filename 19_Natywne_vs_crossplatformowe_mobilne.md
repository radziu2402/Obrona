# Natywne oraz cross-platformowe technologie tworzenia aplikacji mobilnych

## Kontekst i dylema dewelopera mobilnego

Rynek aplikacji mobilnych jest dziś zdominowany przez dwie platformy: Android od Google z około 72 procentami udziału globalnego i iOS od Apple z około 27 procentami. Obie platformy mają własne języki programowania, własne frameworki UI, własne API systemowe i własne sklepy aplikacji.

Deweloper staje przed fundamentalnym pytaniem: tworzyć aplikację oddzielnie dla każdej platformy, korzystając z natywnych technologii, czy użyć jednej technologii, która pozwoli dostarczyć aplikację na obie platformy jednocześnie? To nie jest pytanie akademickie – ma ogromne konsekwencje kosztowe, czasowe i jakościowe.

## Technologie natywne

Natywne podejście oznacza używanie technologii dedykowanych dla konkretnej platformy, zalecanych przez jej producenta.

Dla Androida oficjalnym językiem od 2017 roku jest Kotlin. Jest to nowoczesny, zwięzły język działający na JVM, w pełni interoperacyjny z Javą. Android Studio to dedykowane IDE oparte na IntelliJ IDEA od JetBrains. Interfejs użytkownika historycznie definiuje się przez pliki XML, ale od 2021 roku Google promuje Jetpack Compose – deklaratywny framework UI analogiczny do SwiftUI i React. Zamiast opisywać strukturę XML i programować animacje imperatywnie, w Compose opisujesz co chcesz wyświetlić, a framework sam zarządza aktualizacjami. Ekosystem Jetpack to zestaw bibliotek Google: Room do SQLite, ViewModel i LiveData do zarządzania stanem, Navigation do nawigacji między ekranami, WorkManager do zadań w tle, Hilt do wstrzykiwania zależności.

Dla iOS oficjalnym językiem jest Swift od 2014 roku, który zastąpił Objective-C. Swift jest bezpieczny typowo, nowoczesny i bardzo szybki. Xcode to jedyne oficjalne IDE dla iOS, dostępne tylko na macOS – co jest ograniczeniem dla deweloperów na Windowsie. SwiftUI, wprowadzone w 2019 roku, to deklaratywny framework UI analogiczny do Compose. UIKit to starszy, imperatywny framework UI, wciąż szeroko używany. Combine to reaktywny framework do zarządzania asynchronicznym przepływem danych.

## Zalety i wady podejścia natywnego

Zalety natywnego tworzenia są klarowne. Wydajność jest najlepsza – kod kompilowany natywnie, bezpośredni dostęp do GPU i CPU procesora. Pełny, natychmiastowy dostęp do każdej nowej funkcji systemu i sprzętu – Face ID, NFC, ARKit, HealthKit pojawiają się w SDK od razu po premierze urządzenia. UI jest w pełni zgodny z wytycznymi platformy – Material Design na Androidzie, Human Interface Guidelines na iOS – co użytkownicy oczekują i doceniają. Tooling jest najlepszy – profiler, debugger i testy są ściśle zintegrowane z platformą.

Wady są równie oczywiste. Dwa osobne codebasy to główny problem – logika biznesowa musi być zaimplementowana dwukrotnie, osobno w Kotlinie i osobno w Swifcie. To podwajanie kosztów utrzymania, testowania i wdrożeń. Wymaga dwóch specjalistycznych zespołów lub jednego zespołu znającego obie platformy. Ta sama funkcja musi być zaimplementowana dwukrotnie, co spowalnia iteracje.

## Flutter – jedna baza kodu, własny renderer

Flutter od Google, wydany stabilnie w 2018 roku, to dziś najpopularniejsza technologia cross-platform. Używa języka Dart stworzonego przez Google.

Rewolucyjne podejście Fluttera polega na tym, że nie używa natywnych komponentów UI platformy. Zamiast tego Flutter rysuje całe UI samodzielnie na canvasie przez silnik Skia lub nowszy Impeller. To tak, jakby gra rysowała własne UI zamiast używać systemowych przycisków – pełna kontrola nad każdym pikselem.

Architektura Fluttera ma trzy warstwy: framework Dart z widgetami, silnik C++ z renderingiem i warstwa platformy. Platform Channels umożliwia wywołanie natywnego kodu Android lub iOS gdy potrzeba – dostęp do funkcji systemowych, których Flutter nie obsługuje bezpośrednio.

Wszystko w Flutterze jest widgetem – przyciski, tekst, layout, efekty wizualne. Widgety Stateless nie mają stanu i są niezmienne. Widgety Stateful zarządzają stanem przez setState. Flutter posiada bogaty zestaw widgetów Material Design i Cupertino imitujących styl iOS.

Zalety Fluttera są istotne. Pixel-perfect UI jest identyczny na Android i iOS, bo Flutter nie polega na natywnych komponentach. Wydajność jest bardzo dobra – Dart kompilowany do ARM, 60 lub 120 klatek na sekundę. Hot reload pozwala zobaczyć zmiany UI natychmiast bez restartowania aplikacji – to ogromna produktywność. Flutter działa też na web, Windows, macOS i Linuksie z tego samego kodu.

Wady to przede wszystkim Dart – mało popularny język poza ekosystemem Flutter, mniejsza społeczność niż JavaScript czy Kotlin. Rozmiar aplikacji jest większy, bo silnik Flutter dodaje kilka megabajtów. Custom rendering może nie wyglądać identycznie jak natywne komponenty – dla niektórych użytkowników jest to nienaturalne.

## React Native – JavaScript na mobile

React Native od Meta, wydany w 2015 roku, pozwala pisać aplikacje mobilne w JavaScript lub TypeScript, używając komponentów React.

Kluczowa różnica od Fluttera: React Native używa natywnych komponentów UI. Komponent View w React Native staje się android.view.View na Androidzie i UIView na iOS. Interfejs wygląda natywnie, bo to naprawdę natywne komponenty.

Oryginalną architekturę stanowił Bridge – asynchroniczny most między wątkiem JavaScript a natywnym wątkiem. To było wąskie gardło wydajności, bo komunikacja wymagała serializacji i deserializacji JSON. Nowa architektura JSI – JavaScript Interface – umożliwia bezpośrednie wywołania C++ z JavaScript bez mostu, dramatycznie poprawiając wydajność.

Zalety React Native to przede wszystkim dostępność dla deweloperów webowych znających React. Hot Reload przyspiesza iteracje. Expo to managed workflow znacznie upraszczający development – nie trzeba instalować Xcode ani Android Studio.

Wady: mimo nowej architektury, pewne operacje wciąż wymagają przeskoku przez most. Natywne moduły wymagają osobnych implementacji dla Android i iOS. Debugowanie wielowątkowe jest bardziej złożone. Wyższy koszt integracji z istniejącym kodem natywnym.

## Kotlin Multiplatform – współdzielenie logiki, natywne UI

Kotlin Multiplatform, w skrócie KMP, to podejście pośrednie, które zdobywa rosnącą popularność. Idea jest taka: współdziel logikę biznesową napisaną raz w Kotlinie, ale pisz UI natywnie dla każdej platformy.

Wspólny moduł Kotlin zawiera logikę biznesową, modele danych, komunikację z API, obsługę bazy danych, reguły biznesowe. Aplikacja Android używa tego modułu i dodaje natywny UI w Jetpack Compose. Aplikacja iOS używa tego samego modułu i dodaje natywny UI w SwiftUI.

Zalety: natywny UI na każdej platformie bez kompromisów, eliminacja duplikacji logiki, Kotlin jest naturalnym językiem na Androidzie. Spotify, Netflix, Cash App używają KMP produkcyjnie. Wady: wciąż potrzeba znać Swift i SwiftUI dla iOS, złożona konfiguracja, stosunkowo nowe z ciągłymi zmianami API.

## Ionic – podejście hybrydowe przez WebView

Ionic to podejście hybrydowe – aplikacja to w istocie strona internetowa wyświetlana w WebView. HTML, CSS, JavaScript, frameworki takie jak Angular lub React. Capacitor lub Cordova zapewniają most do natywnych API.

Zaletą jest używanie dokładnie tych samych technologii co web, plus możliwość dostarczenia aplikacji na web i mobile z jednej bazy kodu. Wada to słaba wydajność w porównaniu z natywnym lub Flutterem, nienatywny wygląd UI i ograniczony dostęp do zaawansowanych API platformy.

## Kiedy co wybrać

Decyzja powinna być pragmatyczna. Przy ograniczonym budżecie dla startupu Flutter lub React Native są rozsądnym wyborem – jeden zespół, jeden codebase, szybkie wejście na rynek. Jeśli aplikacja wymaga najwyższej wydajności, intensywnej grafiki lub natychmiastowego dostępu do nowych funkcji platformy – podejście natywne jest właściwe. Jeśli duży zespół i tak potrzebuje Kotlina na Androidzie, KMP jest naturalnym wyborem do eliminacji duplikacji logiki. Jeśli firma ma już kompetencje webowe i priorytetem jest web + mobile – Ionic może być sensowny.

## Podsumowanie

Nie ma jednej odpowiedzi na pytanie, które podejście jest najlepsze. Aplikacje natywne oferują najlepszą wydajność i UX kosztem duplikacji pracy i wyższych kosztów. Flutter jest dziś najdojrzalszą platformą cross-platform z doskonałą wydajnością. React Native jest atrakcyjny dla ekosystemu JavaScript. KMP to eleganckie podejście dla firm inwestujących w Kotlin. Trendem w branży jest cross-platform, ale dla aplikacji wymagających najwyższej jakości – premium games, AR, specjalistyczne narzędzia – podejście natywne pozostaje standardem.
