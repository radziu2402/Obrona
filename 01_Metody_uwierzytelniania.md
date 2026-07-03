# Metody uwierzytelniania użytkowników w systemach komputerowych

## Czym jest uwierzytelnianie i dlaczego jest ważne

Uwierzytelnianie, z angielskiego *authentication*, to proces weryfikacji tożsamości użytkownika lub systemu – czyli odpowiedź na pytanie: „czy ten kto twierdzi, że jest Janem Kowalskim, naprawdę nim jest?". Jest to absolutna podstawa bezpieczeństwa każdego systemu informatycznego, bo bez prawidłowego uwierzytelnienia nie możemy mówić o autoryzacji, kontroli dostępu ani audycie. Innymi słowy – jeśli nie wiemy, kto jest po drugiej stronie, nie możemy mu w nic ufać.

W teorii bezpieczeństwa wyróżniamy trzy fundamentalne czynniki, na których opiera się uwierzytelnianie. Pierwszy to coś, co wiemy – na przykład hasło, PIN, odpowiedź na pytanie bezpieczeństwa. Drugi to coś, co mamy – karta inteligentna, token sprzętowy, telefon komórkowy. Trzeci to coś, czym jesteśmy – czyli biometria: odcisk palca, twarz, tęczówka oka. Im więcej tych czynników łączymy, tym silniejsze jest uwierzytelnianie.

## Uwierzytelnianie hasłem – najprostsze i najpopularniejsze

Najstarszą i wciąż najpowszechniejszą metodą jest hasło. Użytkownik wprowadza tajny ciąg znaków, który system porównuje z przechowywanym wzorcem. Kluczowe jest to, że dobrze zaprojektowane systemy nigdy nie przechowują haseł w postaci jawnej – zamiast tego przechowują ich skrót kryptograficzny, czyli hash, obliczony za pomocą funkcji takich jak bcrypt, scrypt lub Argon2.

Dlaczego ważna jest tu funkcja hashująca? Bo jest jednokierunkowa – z hasza nie można odtworzyć oryginalnego hasła. Do tego dochodzi mechanizm soli, czyli losowego ciągu dołączanego do hasła przed hashowaniem. Dzięki temu nawet jeśli dwóch użytkowników ma to samo hasło, ich hasze będą różne. To uniemożliwia używanie tak zwanych tęczowych tablic – czyli preobliczonych tablic mapujących hasze na oryginalne hasła.

Dawniej stosowano MD5 i SHA-1, ale oba algorytmy zostały złamane i dziś są absolutnie nieakceptowalne do przechowywania haseł. Nowoczesne biblioteki jak bcrypt czy Argon2 są celowo powolne – obliczenie jednego hasza zajmuje setki milisekund, co sprawia, że ataki brute-force stają się niepraktyczne.

Hasła są atakowane na wiele sposobów. Atak brute-force polega na sprawdzaniu wszystkich możliwych kombinacji. Atak słownikowy używa znanych haseł i ich wariantów. Phishing to wyłudzenie hasła od samego użytkownika przez fałszywą stronę. Credential stuffing to użycie haseł skradzionych z innych serwisów – co jest groźne, bo ludzie używają tych samych haseł wszędzie.

Zaletą haseł jest prostota i brak wymagań sprzętowych. Wadą – podatność na błędy użytkowników, którzy wybierają słabe hasła albo używają ich w wielu miejscach.

## Uwierzytelnianie wieloskładnikowe – MFA i 2FA

Uwierzytelnianie wieloskładnikowe, czyli MFA lub w wersji dwuskładnikowej 2FA, wymaga potwierdzenia tożsamości za pomocą co najmniej dwóch różnych czynników z wymienionych wcześniej kategorii. Nawet jeśli atakujący zdobędzie hasło, bez drugiego składnika nie wejdzie do systemu.

Najpopularniejszą metodą drugiego składnika jest TOTP – Time-based One-Time Password, opisany w standardzie RFC 6238. To właśnie sześciocyfrowy kod generowany co 30 sekund przez aplikacje takie jak Google Authenticator czy Authy. Algorytm TOTP oblicza kod na podstawie wspólnego sekretu i aktualnego czasu, więc każde 30 sekund kod się zmienia. Atakujący przechwycony kod jest bezużyteczny po upływie tego okna.

Słabszą metodą jest kod SMS – jest wygodny, ale podatny na tak zwany SIM swapping, czyli przejęcie numeru telefonu przez atakującego za pomocą socjotechniki wobec operatora komórkowego.

Nowoczesną i bardzo bezpieczną metodą są klucze sprzętowe zgodne ze standardem FIDO2 i WebAuthn – na przykład YubiKey. Klucz prywatny nigdy nie opuszcza urządzenia, a uwierzytelnianie opiera się na kryptografii asymetrycznej i challenge-response z domeną strony. Dzięki temu takie klucze są odporne na phishing – nawet jeśli użytkownik jest na fałszywej stronie, klucz odrzuci żądanie, bo domena się nie zgadza.

MFA drastycznie zmniejsza ryzyko przejęcia konta, ale ma wady: użytkownik może stracić dostęp do drugiego składnika, a koszty infrastruktury SMS mogą być znaczące dla dużych organizacji.

## Biometria – coś, czym jesteśmy

Biometria to uwierzytelnianie na podstawie unikalnych cech fizycznych lub behawioralnych użytkownika. Do biometrii fizjologicznej należą odcisk palca, rozpoznawanie twarzy, skan tęczówki lub siatkówki oka, geometria dłoni, wzór żył. Do biometrii behawioralnej należy dynamika pisania na klawiaturze, chód, podpis odręczny czy wzorzec głosu.

Systemy biometryczne ocenia się za pomocą dwóch wskaźników. FAR, czyli False Acceptance Rate, to odsetek przypadków, gdy obca osoba zostaje błędnie wpuszczona. FRR, czyli False Rejection Rate, to odsetek przypadków, gdy właściciel jest błędnie odrzucony. Punkt, w którym te dwa wskaźniki się równają, nazywamy EER – Equal Error Rate – i jest miarą jakości systemu.

Ważną kwestią jest to, jak przechowywane są dane biometryczne. Nigdy nie przechowuje się surowych danych, lecz matematyczną reprezentację cech, zwaną templatem. Na urządzeniach mobilnych odbywa się to w TEE – Trusted Execution Environment, czyli izolowanym obszarze procesora, takim jak ARM TrustZone, który jest oddzielony od reszty systemu.

Biometria ma wielką zaletę: nie można jej zapomnieć ani zgubić. Jest wygodna dla użytkownika. Wadą jest nieodwołalność – jeśli wyciekną dane biometryczne, nie możemy zmienić odcisku palca jak hasła. Pojawiają się też problemy środowiskowe – brudne ręce, słabe oświetlenie przy skanowaniu twarzy. Wreszcie biometria rodzi poważne kwestie prywatności i ochrony danych osobowych w kontekście RODO.

## Certyfikaty i PKI

Uwierzytelnianie oparte na certyfikatach wykorzystuje kryptografię asymetryczną. Każdy uczestnik ma parę kluczy: klucz prywatny, który nigdy nie jest udostępniany, oraz klucz publiczny zawarty w certyfikacie X.509 podpisanym przez zaufany urząd certyfikacji, czyli CA.

Przebieg uwierzytelniania wygląda następująco: serwer wysyła losowe wyzwanie, klient podpisuje je swoim kluczem prywatnym, serwer weryfikuje podpis przy użyciu klucza publicznego z certyfikatu. Atakujący, który nie ma klucza prywatnego, nie może wygenerować prawidłowego podpisu. Tę samą zasadę stosuje HTTPS, karty inteligentne takie jak e-dowód, podpis kwalifikowany czy VPN.

Jest to metoda bardzo bezpieczna i odporna na phishing, ale wymaga złożonej infrastruktury PKI, zarządzania cyklem życia certyfikatów i mechanizmów unieważniania.

## SSO i protokoły federacyjne

Single Sign-On to mechanizm jednorazowego logowania do wielu systemów. Użytkownik uwierzytelnia się raz u dostawcy tożsamości, w skrócie IdP, i uzyskuje dostęp do wielu dostawców usług. Przykładem jest logowanie przez konto Google czy Facebook.

Kluczowe protokoły to SAML 2.0 – oparty na XML, stosowany w korporacjach. OAuth 2.0 – framework autoryzacji dla API. OpenID Connect – warstwa tożsamości zbudowana nad OAuth 2.0, używana do logowania przez konta społecznościowe. Kerberos – stosowany w sieciach Windows z Active Directory, gdzie centralne centrum dystrybucji kluczy wydaje bilety dostępu do poszczególnych usług.

SSO jest wygodne i ułatwia zarządzanie tożsamościami, ale ma poważną wadę: jedno skompromitowane konto oznacza dostęp do wszystkich powiązanych systemów. To single point of failure z perspektywy bezpieczeństwa.

## Passkeys i przyszłość bez haseł

Passkeys to nowoczesna metoda całkowicie eliminująca hasła. Opiera się na standardzie FIDO2 i parach kluczy asymetrycznych przypisanych do urządzenia. Klucz prywatny nigdy nie opuszcza urządzenia i nie jest przesyłany przez sieć. Uwierzytelnianie odbywa się biometrycznie lub PIN-em urządzenia. Passkeys są synchronizowane przez chmurę – iCloud Keychain u Apple, Google Password Manager u Google. Są odporne na phishing z tej samej przyczyny co klucze sprzętowe FIDO2.

## Podsumowanie i trendy

Podsumowując, nie istnieje jedna idealna metoda uwierzytelniania. Hasła są proste, ale słabe. Biometria jest wygodna, ale nieodwołalna. Certyfikaty PKI są bardzo bezpieczne, ale złożone. Optymalnym podejściem jest wieloskładnikowość – łączenie dwóch lub więcej czynników.

Trendy w tej dziedzinie to przede wszystkim model Zero Trust, który zakłada, że żadnemu użytkownikowi ani urządzeniu nie ufa się domyślnie, niezależnie od lokalizacji. Continuous Authentication to ciągła weryfikacja tożsamości na podstawie zachowania użytkownika. A kierunek, który wyraźnie dominuje, to świat bez haseł – passkeys wspierane przez Apple, Google i Microsoft stają się nowym standardem. Kluczową zasadą pozostaje obrona w głąb – łączenie wielu warstw zabezpieczeń, bo żadna pojedyncza metoda nie jest niezawodna.
