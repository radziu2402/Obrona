# Mechanizmy ochrony danych w systemach operacyjnych

## Dlaczego ochrona na poziomie systemu operacyjnego jest kluczowa

System operacyjny jest najważniejszą warstwą oprogramowania zarządzającą wszystkimi zasobami komputera – pamięcią, procesorami, plikami, urządzeniami. To sprawia, że jest jednocześnie pierwszą linią obrony i najbardziej atrakcyjnym celem dla atakujących. Mechanizmy ochrony wbudowane w system operacyjny działają ciągle, w tle, bez udziału użytkownika, i chronią zarówno przed złośliwym oprogramowaniem, jak i przed błędami w aplikacjach czy nieautoryzowanym dostępem innych użytkowników.

## Izolacja procesów przez wirtualną pamięć

Jednym z fundamentalnych mechanizmów ochrony jest wirtualna przestrzeń adresowa. Każdy uruchomiony proces w nowoczesnym systemie operacyjnym działa we własnej, izolowanej przestrzeni adresowej. Procesor, a konkretnie jego jednostka MMU – Memory Management Unit – tłumaczy adresy wirtualne, których używa proces, na rzeczywiste adresy fizyczne w RAM, przez struktury zwane tablicami stron. Dzięki temu jeden proces nie ma żadnej bezpośredniej możliwości odczytu ani zapisu do pamięci innego procesu. Nawet jeśli aplikacja zawiera błąd prowadzący do przepełnienia bufora, nie może on automatycznie skompromitować innych aplikacji.

Każda strona pamięci ma przypisane atrybuty dostępu: odczyt, zapis i wykonanie. Mechanizm DEP – Data Execution Prevention – albo sprzętowo zwany bitem NX, czyli No-Execute, oznacza obszary pamięci przeznaczone na dane jako niewykonywalne. To uniemożliwia klasyczny atak, w którym atakujący wstrzykuje złośliwy kod do segmentu danych i próbuje go wykonać.

ASLR, czyli Address Space Layout Randomization, losowo rozmieszcza kluczowe obszary pamięci – stos, stertę, biblioteki dynamiczne – przy każdym uruchomieniu. Ataki eksploitacyjne często wymagają znajomości dokładnych adresów w pamięci, a randomizacja sprawia, że te adresy są za każdym razem inne, co ogromnie utrudnia opracowanie działającego exploita.

Dodatkową warstwą ochrony stosu jest tzw. stack canary – wartość strażnicza umieszczana przez kompilator na stosie między zmiennymi lokalnymi a adresem powrotu z funkcji. Przed powrotem z funkcji system sprawdza, czy ta wartość nie została nadpisana. Jeśli tak – znaczy to, że doszło do przepełnienia bufora i program jest natychmiast zatrzymywany.

## Tryby pracy procesora i przejście do jądra

Architektura x86 definiuje tzw. pierścienie ochrony, od Ring 0 do Ring 3. Ring 0 to tryb jądra, w którym działa sam system operacyjny i ma pełny, nieograniczony dostęp do sprzętu. Ring 3 to tryb użytkownika, w którym działają aplikacje i który ma silnie ograniczone uprawnienia. Przejście z trybu użytkownika do trybu jądra odbywa się wyłącznie przez ściśle kontrolowany mechanizm wywołań systemowych – syscall – gdzie jądro weryfikuje, czy żądana operacja jest dozwolona.

SMEP, czyli Supervisor Mode Execution Prevention, oraz SMAP, czyli Supervisor Mode Access Prevention, to sprzętowe rozszerzenia uniemożliwiające jądru przypadkowe wykonanie kodu ze stron użytkownika lub niekontrolowany dostęp do danych użytkownika. Eliminuje to całą klasę ataków, w których atakujący próbował zmusić jądro do wykonania kodu umieszczonego w przestrzeni użytkownika.

## Kontrola dostępu – DAC, MAC i RBAC

Kontrola dostępu do zasobów takich jak pliki, gniazda sieciowe czy urządzenia może być realizowana na kilka sposobów.

Model DAC, czyli Discretionary Access Control, stosowany w systemach Unix/Linux i Windows, zakłada, że każdy zasób ma właściciela, który sam decyduje, kto ma do niego dostęp. W Linuksie wyrażane jest to przez trzy zestawy uprawnień odczyt-zapis-wykonanie dla właściciela, grupy i pozostałych, a bardziej granularnie przez listy ACL.

Model MAC, czyli Mandatory Access Control, jest znacznie silniejszy i stosowany w systemach wysokiego bezpieczeństwa. Politykę dostępu narzuca system, nie właściciel pliku. Implementacje to SELinux i AppArmor w Linuksie. W SELinuksie każdy zasób i każdy proces mają etykietę bezpieczeństwa, a reguły polityki precyzyjnie określają, kto co może robić. Aplikacja webowa skompromitowana przez atakującego nie może wyjść poza swój zdefiniowany kontekst bezpieczeństwa.

Model RBAC, czyli Role-Based Access Control, przypisuje uprawnienia do ról, a nie bezpośrednio do użytkowników. Użytkownik dostaje rolę, na przykład administrator czy operator, i dziedziczy jej uprawnienia. To znacznie ułatwia zarządzanie w dużych organizacjach.

Kluczową zasadą towarzyszącą wszystkim tym modelom jest zasada najmniejszego uprawnienia – każdy proces i każdy użytkownik powinien mieć dostęp wyłącznie do zasobów niezbędnych do wykonania swojego zadania. To ogranicza potencjalne szkody w razie ataku.

## Szyfrowanie danych na dysku

Samo przechowywanie haseł i kontrola dostępu nie wystarczą, jeśli atakujący ma fizyczny dostęp do dysku twardego. Tu wkracza szyfrowanie. BitLocker w systemie Windows i LUKS w Linuksie szyfrują cały wolumin dyskowy kluczem symetrycznym AES. Klucz szyfrujący jest przechowywany i chroniony przez TPM – Trusted Platform Module – czyli dedykowany układ kryptograficzny zamontowany na płycie głównej.

TPM pełni kilka ważnych funkcji: przechowuje bezpiecznie klucze kryptograficzne, weryfikuje integralność platformy przy starcie i stanowi podstawę dla mechanizmu Secure Boot. Secure Boot, zanim załaduje bootloader i jądro systemu operacyjnego, weryfikuje ich kryptograficzne podpisy. Jeśli ktoś podmienił bootloader na złośliwą wersję, podpis nie będzie pasował i uruchomienie zostanie zablokowane. Chroni to przed bootkitami, czyli złośliwym oprogramowaniem działającym jeszcze przed uruchomieniem systemu.

## Sandboxing i izolacja aplikacji

Sandboxing polega na izolowaniu procesów lub aplikacji od reszty systemu. W Linuksie realizuje się to przez kilka mechanizmów. Seccomp, czyli secure computing mode, pozwala zdefiniować dla procesu białą listę dozwolonych wywołań systemowych – jeśli aplikacja próbuje wywołać cokolwiek spoza listy, jądro natychmiast ją zabija. Namespaces tworzą izolowane widoki zasobów systemowych – procesu, sieci, systemu plików, użytkowników. Cgroups ograniczają ilość CPU, pamięci i innych zasobów, jakich może użyć dana grupa procesów. Te trzy mechanizmy stanowią fundament konteneryzacji – Docker używa ich wewnętrznie.

## Audyt i monitorowanie

Sama ochrona to nie wszystko – trzeba też wiedzieć, co się dzieje. Linux Audit Framework, realizowany przez demona auditd, pozwala monitorować wywołania systemowe, dostęp do plików, zmiany uprawnień i wiele innych zdarzeń. Windows Event Log rejestruje zdarzenia bezpieczeństwa, systemowe i aplikacyjne. W środowiskach korporacyjnych logi z wielu systemów trafiają do systemu SIEM – Security Information and Event Management – który koreluje je w czasie rzeczywistym i wykrywa podejrzane wzorce zachowań.

## Podsumowanie

Ochrona danych w systemach operacyjnych jest wielowarstwowa i obejmuje mechanizmy sprzętowe, takie jak MMU, bit NX, TPM czy TrustZone, mechanizmy systemowe, takie jak kontrola dostępu, szyfrowanie, sandboxing i Secure Boot, oraz proceduralne, takie jak audyt i monitoring. Żaden pojedynczy mechanizm nie zapewnia pełnego bezpieczeństwa – dopiero ich kombinacja tworzy skuteczną ochronę. To właśnie nazywamy obroną w głąb – im więcej warstw ochrony, tym trudniej atakującemu dotrzeć do celu.
