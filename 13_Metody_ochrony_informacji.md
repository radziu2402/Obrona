# Metody ochrony informacji

## Trzy filary bezpieczeństwa informacji

Ochrona informacji to całokształt środków technicznych, organizacyjnych i prawnych mających na celu zapewnienie bezpieczeństwa danych. Podstawą jest tzw. triada CIA: Confidentiality, czyli poufność – informacja dostępna tylko dla uprawnionych; Integrity, czyli integralność – informacja nie jest nieautoryzowanie modyfikowana; Availability, czyli dostępność – informacja jest dostępna wtedy, gdy jest potrzebna.

Oprócz triady CIA mamy dodatkowe atrybuty: autentyczność – możemy zweryfikować tożsamość nadawcy; niezaprzeczalność – nadawca nie może zaprzeczyć, że wysłał wiadomość; oraz rozliczalność – każdą akcję można przypisać konkretnemu podmiotowi.

## Kryptografia symetryczna

Kryptografia symetryczna to metoda, w której zarówno nadawca jak i odbiorca używają tego samego klucza do szyfrowania i deszyfrowania.

Najważniejszym algorytmem symetrycznym jest AES – Advanced Encryption Standard. Przyjęty przez NIST w 2001 roku, stał się absolutnym standardem i jest podstawą praktycznie wszystkich nowoczesnych systemów bezpieczeństwa. AES operuje na blokach 128-bitowych i obsługuje klucze 128, 192 lub 256 bitów. Wykonuje od 10 do 14 rund transformacji, w zależności od długości klucza. Procesory Intel i AMD mają wbudowane instrukcje AES-NI przyspieszające obliczenia sprzętowo.

Wcześniejszy DES, Data Encryption Standard, miał tylko 56-bitowy klucz i dziś jest trywialnie łamany brute-force. Triple-DES stosował DES trzykrotnie i był używany do niedawna, ale też jest wycofywany.

Samo szyfrowanie blokowe wymaga trybu pracy, który determinuje jak szyfrowane są kolejne bloki. Tryb ECB jest niebezpieczny – każdy blok szyfrowany niezależnie, więc identyczne bloki danych dają identyczne bloki zaszyfrowane, co ujawnia wzorce. Tryb CBC chainuje bloki – każdy blok danych jest XORowany z poprzednim zaszyfrowanym blokiem. Najważniejszym współcześnie trybem jest GCM – Galois/Counter Mode – który jednocześnie szyfruje i uwierzytelnia dane. To tzw. AEAD, Authenticated Encryption with Associated Data, i jest standardem w TLS 1.3 i WPA3.

Dla urządzeń mobilnych i IoT bez sprzętowego AES świetną alternatywą jest ChaCha20-Poly1305 – algorytm strumieniowy autorstwa Daniela Bernsteina, który jest szybki bez sprzętowej akceleracji.

## Kryptografia asymetryczna

Kryptografia asymetryczna, zwana też kryptografią klucza publicznego, rozwiązuje fundamentalny problem kryptografii symetrycznej – jak bezpiecznie wymienić klucz przez niezabezpieczony kanał.

W kryptografii asymetrycznej każdy uczestnik ma parę kluczy: klucz publiczny, który można swobodnie udostępniać, oraz klucz prywatny, który musi pozostać tajny. Co zaszyfrowane kluczem publicznym może odszyfrować tylko klucz prywatny. Co podpisane kluczem prywatnym może zweryfikować każdy posiadający klucz publiczny.

RSA jest klasycznym algorytmem asymetrycznym, opartym na trudności faktoryzacji iloczynu dwóch dużych liczb pierwszych. Bezpieczne klucze RSA mają dziś minimum 2048 bitów, zalecane 3072 lub 4096. RSA jest stosunkowo wolny i używany głównie do wymiany kluczy symetrycznych i podpisów.

ECC – Elliptic Curve Cryptography – opiera się na trudności problemu logarytmu dyskretnego na krzywych eliptycznych. Kluczowa zaleta: klucz 256-bitowy w ECC oferuje bezpieczeństwo porównywalne z kluczem 3072-bitowym w RSA, przy dramatycznie mniejszym rozmiarze i szybszych operacjach. Dlatego ECC dominuje w nowoczesnych systemach. Krzywa Curve25519 autorstwa Bernsteina jest szczególnie ceniona za bezpieczeństwo i wydajność.

Protokół Diffie-Hellman, a konkretnie jego eliptyczna odmiana ECDHE z ephemeral keys, to mechanizm uzgadniania klucza. Obie strony wymieniają klucze publiczne i niezależnie obliczają ten sam klucz sesji, którego nikt podsłuchujący nie może odtworzyć. Litera E w ECDHE oznacza ephemeral – klucze są tymczasowe i jednorazowe, co zapewnia forward secrecy.

## Funkcje haszujące

Kryptograficzne funkcje haszujące przyjmują dane dowolnej długości i zwracają ciąg stałej długości. Są jednokierunkowe – nie da się odtworzyć danych z hasza. Deterministyczne – te same dane zawsze dają ten sam wynik. Mają efekt lawinowy – zmiana jednego bitu zmienia połowę hasha. Są odporne na kolizje.

MD5 i SHA-1 są złamane – znaleziono dla nich kolizje – i nie mogą być używane do bezpieczeństwa. SHA-256 i SHA-3 są dziś bezpiecznymi standardami. BLAKE2 i BLAKE3 są nowocześniejszymi alternatywami o bardzo dobrej wydajności.

Do hashowania haseł nie używamy zwykłych funkcji haszujących, bo są za szybkie – atakujący może sprawdzić miliardy kombinacji na sekundę na GPU. Zamiast tego używamy celowo wolnych funkcji: bcrypt z konfigurowalnym parametrem czasu, scrypt uwzględniający dodatkowo pamięć, albo Argon2, zwyciężca Password Hashing Competition z 2015 roku, który jest zarówno czasowo jak i pamięciowo kosztowny, co czyni go odpornym na ataki z użyciem GPU i ASIC.

## Podpisy cyfrowe

Podpis cyfrowy zapewnia autentyczność i niezaprzeczalność. Podpisujący oblicza hasz dokumentu i szyfruje go swoim kluczem prywatnym – to jest podpis. Weryfikujący odszyfrowuje podpis kluczem publicznym podpisującego i sprawdza, czy wynik zgadza się z haszem dokumentu. Jeśli tak – dokument nie był zmodyfikowany i pochodzi od właściciela klucza prywatnego.

Algorytmy podpisów to RSA-PSS, ECDSA używany w Bitcoin i TLS, oraz EdDSA z wariantem Ed25519, który jest szybszy, deterministyczny i bezpieczniejszy od ECDSA.

Podpisy cyfrowe stosuje się do podpisywania kodu oprogramowania – weryfikacja, że plik pochodzi od wydawcy i nie był modyfikowany. Do certyfikatów X.509. Do kwalifikowanego podpisu elektronicznego mającego moc prawną dokumentu papierowego. Do transakcji blockchain.

## PKI – infrastruktura klucza publicznego

PKI to system zaufania, który pozwala zweryfikować, że klucz publiczny rzeczywiście należy do deklarowanej osoby. CA – Certificate Authority – to zaufana instytucja wystawiająca i podpisująca certyfikaty X.509. Certyfikat to elektroniczny dokument wiążący klucz publiczny z tożsamością właściciela i podpisany przez CA.

Przeglądarki przychodzą z preinstalowaną listą zaufanych Root CA. Certyfikaty walidacji domeny DV, jak te wydawane za darmo przez Let's Encrypt, wymagają tylko potwierdzenia kontroli nad domeną. Certyfikaty OV i EV wymagają weryfikacji organizacji.

Kluczowym problemem PKI jest unieważnianie certyfikatów. CRL to lista unieważnionych certyfikatów, ale jest duża i rzadko aktualizowana. OCSP pozwala sprawdzać status certyfikatu online w czasie rzeczywistym. Certificate Transparency to publiczne logi wszystkich wystawionych certyfikatów, co umożliwia wykrywanie certyfikatów wystawionych w złej wierze.

## Szyfrowanie danych w spoczynku i tranzycie

Dane wymagają ochrony w trzech stanach. W spoczynku, czyli na dyskach, chroni je szyfrowanie woluminów przez BitLocker, LUKS, FileVault, albo Transparent Data Encryption na poziomie bazy danych. Klucze przechowywane są w HSM – Hardware Security Module.

W tranzycie przez sieć chronione są przez TLS 1.3. End-to-End Encryption, stosowany przez komunikatory Signal i WhatsApp, oznacza że dostawca usługi też nie może odczytać wiadomości – klucze trzymane są tylko na urządzeniach użytkowników.

W użyciu – gdy dane są przetwarzane w pamięci – chronią je TEE, czyli Trusted Execution Environment, jak Intel SGX czy ARM TrustZone, które izolują obliczenia w enklawach chronionych nawet przed systemem operacyjnym.

## Steganografia

Warto wspomnieć o steganografii – ukrywaniu faktu istnienia komunikatu, w odróżnieniu od kryptografii która ukrywa jego treść. Technika LSB polega na ukryciu danych w najmniej znaczących bitach pikseli obrazu – zmiana jest niewidoczna dla oka, ale odbiorca wie jak je odczytać. Cyfrowe znaki wodne to zastosowanie steganografii do ochrony praw autorskich.

## Regulacje i standardy

Metodom technicznym towarzyszą regulacje prawne. RODO, czyli GDPR, narzuca wymagania dotyczące ochrony danych osobowych w Unii Europejskiej, w tym obowiązek szyfrowania wrażliwych danych. ISO/IEC 27001 to standard systemu zarządzania bezpieczeństwem informacji. PCI DSS reguluje bezpieczeństwo danych kart płatniczych. FIPS 140-2 to standard dla modułów kryptograficznych obowiązkowy dla dostawców rządowych USA.

## Kryptografia post-kwantowa

Na horyzoncie jest zagrożenie ze strony komputerów kwantowych. Algorytm Shora potrafi rozłożyć liczby na czynniki pierwsze w czasie wielomianowym, co złamie RSA i ECC. NIST w 2022 roku ogłosił pierwsze standardy kryptografii post-kwantowej: CRYSTALS-Kyber do wymiany kluczy i CRYSTALS-Dilithium do podpisów. Migracja na te algorytmy to jedno z największych wyzwań bezpieczeństwa nadchodzącej dekady.

## Podsumowanie

Ochrona informacji łączy kryptografię symetryczną do efektywnego szyfrowania danych, asymetryczną do bezpiecznej wymiany kluczy i podpisów cyfrowych, funkcje haszujące do integralności i przechowywania haseł, PKI do zarządzania tożsamością i zaufaniem, steganografię do ukrywania danych i regulacje prawne wymuszające stosowanie tych technik. Fundamentalna zasada to obrona w głąb – wielowarstwowe zabezpieczenia, gdzie kompromitacja jednej warstwy nie prowadzi do utraty całości.
