# Bezpieczeństwo komunikacji bezprzewodowej i transakcji sieciowych

## Dlaczego komunikacja bezprzewodowa jest szczególnie narażona

Komunikacja bezprzewodowa z natury jest bardziej podatna na ataki niż przewodowa, bo sygnał radiowy rozchodzi się w przestrzeni i może być odbierany przez każdego znajdującego się w zasięgu – bez fizycznego dostępu do kabla. Dlatego szyfrowanie i uwierzytelnianie są tutaj absolutnie krytyczne.

## Ewolucja zabezpieczeń Wi-Fi

Historia bezpieczeństwa Wi-Fi to historia stopniowego naprawiania poważnych błędów projektowych.

Pierwszym standardem był WEP – Wired Equivalent Privacy – wprowadzony w 1999 roku. Używał algorytmu RC4 do szyfrowania i CRC-32 do sprawdzania integralności. Miał krytyczne słabości: statyczny klucz i bardzo krótki wektor inicjalizacyjny, tylko 24-bitowy. Oznaczało to, że po zebraniu wystarczającej ilości ruchu sieciowego – co przy pasywnym nasłuchu zajmuje minuty – można statystycznie odtworzyć klucz. WEP był złamany już w 2001 roku i dziś jest absolutnie zakazany.

WPA z 2003 roku był rozwiązaniem tymczasowym wprowadzonym na czas prac nad lepszym standardem. Użył TKIP – Temporal Key Integrity Protocol – który generował dynamiczne klucze dla każdego pakietu, by obejść problem statycznego klucza. Wciąż jednak używał RC4. WPA był lepszy od WEP, ale nie wystarczający i też był podatny na ataki.

WPA2 z 2004 roku, będący implementacją standardu IEEE 802.11i, to był prawdziwy przełom. Zastąpił RC4 silnym algorytmem AES i używał protokołu CCMP – Counter Mode with CBC-MAC Protocol – który jednocześnie szyfruje i uwierzytelnia dane. WPA2 funkcjonował jako standard przez blisko 15 lat. W 2017 roku odkryto jednak poważną lukę zwaną KRACK – Key Reinstallation Attack – która pozwalała na reinstalację klucza kryptograficznego przez manipulację czteroetapowym handshake'iem. Luka wymagała łatek na wszystkich urządzeniach.

Aktualnym standardem jest WPA3 z 2018 roku. Wprowadza kilka kluczowych ulepszeń. SAE – Simultaneous Authentication of Equals – zastępuje prosty Pre-Shared Key, jest odporny na ataki słownikowe offline i zapewnia forward secrecy, co znaczy, że przechwycony ruch z przeszłości nie może być odszyfrowany nawet po zdobyciu hasła sieciowego. OWE – Opportunistic Wireless Encryption – szyfruje ruch nawet w otwartych sieciach bez hasła. PMF – Protected Management Frames – są teraz obowiązkowe, co eliminuje ataki deautentykacji, używane często do odłączenia klientów i zmuszenia ich do ponownego handshake'u.

## Ataki na sieci Wi-Fi i obrona

Najpoważniejszym atakiem na sieci Wi-Fi jest Evil Twin, czyli fałszywy punkt dostępowy. Atakujący tworzy hotspot o tej samej nazwie co prawdziwy, z silniejszym sygnałem. Nieświadome urządzenia łączą się z atakującym. Przed tym chroni stosowanie 802.1X w sieciach korporacyjnych, gdzie każdy użytkownik ma indywidualne certyfikaty, oraz VPN, który szyfruje ruch niezależnie od sieci.

W sieciach WPA2-Personal można przeprowadzić atak PMKID bez obecności klientów – wystarczy uchwycić ramkę beacon od routera, zawierającą PMKID, i poddać go atakowi słownikowemu offline. Obroną jest silne hasło sieciowe i migracja do WPA3.

## Bezpieczeństwo sieci komórkowych

W sieciach komórkowych ewolucja bezpieczeństwa postępowała podobnie. W sieciach GSM drugiej generacji uwierzytelniała się tylko sieć wobec urządzenia, ale nie odwrotnie. To umożliwiało ataki IMSI Catcher, czyli fałszywych stacji bazowych, które przejmowały połączenia. Algorytm A5/1 używany do szyfrowania został złamany.

W sieciach UMTS trzeciej generacji wprowadzono wzajemne uwierzytelnianie – zarówno sieć jak i urządzenie weryfikują swoją tożsamość. W czwartej generacji LTE szyfrowanie i integralność były znacznie silniejsze, ale protokół SS7 w warstwie sygnalizacyjnej pozostawiał luki pozwalające na śledzenie lokalizacji.

W piątej generacji 5G wprowadzono SUCI – Subscription Concealed Identifier – czyli zaszyfrowany identyfikator abonenta, uniemożliwiający śledzenie przez IMSI Catcher. Wszystkie kluczowe komunikaty sygnalizacyjne są chronione, a network slicing umożliwia tworzenie izolowanych, bezpiecznych wycinków sieci.

## TLS – protokół bezpieczeństwa transakcji internetowych

Dla bezpieczeństwa transakcji internetowych kluczowy jest protokół TLS – Transport Layer Security. Wcześniejszy SSL był podatny na wiele ataków i jest całkowicie wycofany. TLS 1.0 i 1.1 również oficjalnie wycofano w 2021 roku. Aktualnie bezpiecznymi wersjami są TLS 1.2 i TLS 1.3.

TLS 1.3 z 2018 roku wprowadził istotne uproszczenia i usprawnienia. Wyeliminował przestarzałe algorytmy – statyczną wymianę kluczy RSA, algorytm RC4, szyfrowanie 3DES i skrót SHA-1. Skrócił handshake do jednej rundy, co zmniejsza opóźnienie połączenia. Uczynił forward secrecy obowiązkowym – każda sesja używa tymczasowych kluczy efemerycznych, więc nawet ujawnienie klucza prywatnego serwera nie pozwoli na odszyfrowanie przeszłego ruchu. Zaszyfrował też znaczną część samego handshake'u, ukrywając informacje przed podsłuchującym.

Handshake TLS 1.3 wygląda tak: klient wysyła ClientHello z listą obsługiwanych algorytmów i swoim kluczem Diffie-Hellman. Serwer odpowiada ServerHello z wybranym algorytmem i swoim kluczem DH, certyfikatem i dowodem posiadania klucza prywatnego. Klient weryfikuje certyfikat, oblicza wspólny klucz sesji i od tej chwili cała komunikacja jest zaszyfrowana. Ten cały proces zajmuje jedną parę wiadomości.

HTTPS to po prostu HTTP działający wewnątrz TLS. Certyfikat serwera X.509 jest weryfikowany przez łańcuch zaufania do zaufanego urzędu certyfikacji. HSTS – HTTP Strict Transport Security – informuje przeglądarki, że dana domena zawsze powinna być dostępna tylko przez HTTPS, co zapobiega atakom downgrade.

## Bezpieczeństwo transakcji płatniczych

Transakcje kartami płatniczymi online chronione są przez 3D Secure 2.0. To dodatkowa warstwa uwierzytelniania, w której bank analizuje ryzyko transakcji – bierze pod uwagę historię urządzenia, lokalizację, kwotę – i jeśli ryzyko jest niskie, zatwierdza transakcję cicho, bez angażowania użytkownika. Przy wysokim ryzyku żąda dodatkowego potwierdzenia: kodu SMS, biometrii lub PIN-u.

Tokenizacja w płatnościach mobilnych polega na tym, że Apple Pay, Google Pay i Samsung Pay nigdy nie przesyłają prawdziwego numeru karty. Zamiast tego każda karta jest reprezentowana przez token – unikalny, jednorazowy identyfikator bez wartości poza konkretnym systemem. Nawet przechwycenie tokenu jest bezużyteczne dla atakującego.

## Protokoły VPN

VPN szyfruje cały ruch sieciowy między urządzeniem a serwerem VPN. IPsec jest klasycznym protokołem korporacyjnym używającym ESP do szyfrowania i IKEv2 do wymiany kluczy. OpenVPN jest elastyczny i działa przez TLS. WireGuard to nowoczesny, minimalistyczny protokół o zaledwie czterech tysiącach linii kodu – co sprawia, że jest łatwy do audytu bezpieczeństwa – używa sprawdzonych kryptograficznie prymitywów jak Curve25519 i ChaCha20-Poly1305, i jest znacznie szybszy od poprzedników.

## Podsumowanie

Bezpieczeństwo komunikacji bezprzewodowej i transakcji sieciowych opiera się na dobrze zdefiniowanym stosie protokołów: WPA3 dla Wi-Fi, TLS 1.3 dla komunikacji webowej, IPsec lub WireGuard dla VPN. Kluczowe zasady to stosowanie aktualnych standardów z eliminacją przestarzałych, obowiązkowe forward secrecy, wzajemne uwierzytelnianie i szyfrowanie end-to-end. Rosnąca liczba urządzeń IoT i ekspansja sieci 5G stale tworzą nowe wyzwania wymagające ciągłej ewolucji mechanizmów bezpieczeństwa.
