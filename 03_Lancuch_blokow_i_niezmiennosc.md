# Wykorzystanie łańcucha bloków do zapewnienia niezmienności rejestrów danych

## Co to jest blockchain i dlaczego gwarantuje niezmienność

Blockchain, czyli łańcuch bloków, to rozproszona, zdecentralizowana struktura danych zaprojektowana tak, aby raz zapisane informacje były praktycznie niemożliwe do zmodyfikowania bez wykrycia. Został opisany przez Satoshiego Nakamoto w 2008 roku jako fundament kryptowaluty Bitcoin, ale dziś jego zastosowania wykraczają daleko poza finanse.

Żeby zrozumieć, dlaczego blockchain gwarantuje niezmienność, trzeba zacząć od podstaw kryptograficznych.

## Kryptograficzne funkcje haszujące – serce blockchaina

Fundamentem blockchaina są kryptograficzne funkcje haszujące. Przyjmują dane dowolnej wielkości i zwracają ciąg o stałej długości – na przykład 256 bitów w przypadku SHA-256 używanego przez Bitcoin. Te funkcje mają kilka kluczowych własności.

Po pierwsze, są jednokierunkowe – z hasza nie można odtworzyć oryginalnych danych. Po drugie, są deterministyczne – te same dane zawsze dają ten sam wynik. Po trzecie, mają tzw. efekt lawinowy – zmiana nawet jednego bitu w danych całkowicie zmienia wynikowy hasz, co sprawia, że wynik wygląda jak zupełnie niezwiązany z poprzednim. Po czwarte, są odporne na kolizje – komputerowo niemożliwe jest znalezienie dwóch różnych danych dających ten sam hasz.

## Struktura bloku i jak tworzy się łańcuch

Każdy blok w blockchain składa się z nagłówka i danych. W nagłówku znajdują się: hasz poprzedniego bloku – i to jest kluczowy element, timestamp czyli znacznik czasu, wartość zwana nonce oraz korzeń drzewa Merkle'a. W danych przechowywane są właściwe informacje – w przypadku Bitcoin są to transakcje.

Hashowanie łańcuchowe jest mechanizmem, który zapewnia niezmienność. Każdy blok zawiera hasz bloku poprzedniego. Zmiana danych w dowolnym historycznym bloku zmienia jego hasz, co sprawia, że następny blok, który zawiera stary hasz, staje się nieważny. Aby naprawić tę niespójność, trzeba przeliczać wszystkie kolejne bloki – a przy odpowiednio długim łańcuchu i mechanizmie konsensusu jest to obliczeniowo niewykonalne.

Drzewo Merkle'a to binarne drzewo haszowe, gdzie każdy węzeł jest haszem swoich dzieci. Korzeń drzewa, czyli Merkle Root, kryptograficznie reprezentuje całą zawartość bloku. Dzięki temu można efektywnie udowodnić, że konkretna transakcja jest w bloku, bez pobierania całego bloku.

## Mechanizmy konsensusu – jak sieć się zgadza

Samo haszowanie łańcuchowe to nie wszystko. Blockchain jest rozproszony – tysiące węzłów na całym świecie przechowuje kopię łańcucha. Żeby dodać nowy blok, sieć musi się zgodzić, który blok jest prawidłowy. Tu wkraczają algorytmy konsensusu.

Proof of Work, stosowany przez Bitcoin, wymaga od węzła rozwiązania trudnej matematycznej zagadki: znalezienia takiej wartości nonce, żeby hasz bloku zaczynał się od odpowiedniej liczby zer. To wymaga ogromnej mocy obliczeniowej i jest celowo bardzo trudne. Aby sfałszować blockchain oparty na Proof of Work, atakujący musiałby kontrolować ponad 50 procent łącznej mocy obliczeniowej całej sieci – to tzw. atak 51%, który dla dużych sieci jak Bitcoin jest praktycznie niemożliwy ze względu na astronomiczne koszty. Wadą Proof of Work jest gigantyczne zużycie energii elektrycznej.

Proof of Stake, stosowany przez Ethereum po przejściu na wersję 2.0, zastępuje moc obliczeniową stawką finansową. Walidatorzy blokują swoje tokeny jako zabezpieczenie. Nieuczciwym zachowaniem ryzykują utratę tej stawki, co ekonomicznie zniechęca do ataków. Proof of Stake jest znacznie bardziej energooszczędny.

Inne algorytmy to Proof of Authority, używany w prywatnych blockchainach, gdzie zaufane węzły tworzą bloki, oraz PBFT – Practical Byzantine Fault Tolerance – stosowany w Hyperledger Fabric, odporny na błędy bizantyjskie.

## Typy blockchainów i smart kontrakty

Blockchain może być publiczny, jak Bitcoin czy Ethereum, gdzie każdy może uczestniczyć. Może być prywatny, kontrolowany przez jedną organizację, jak Hyperledger Fabric. Lub konsorcyjny, zarządzany przez grupę organizacji, jak R3 Corda stosowany w sektorze finansowym.

Smart kontrakty to programy przechowywane i wykonywane na blockchainie. Najlepiej znane są z platformy Ethereum. Po wdrożeniu ich kod jest niezmienialny i wykonuje się automatycznie po spełnieniu zdefiniowanych warunków, bez żadnego centralnego pośrednika. Jeśli na przykład spełniony jest warunek dostarczenia towaru, smart kontrakt automatycznie zwalnia płatność. Kod smart kontraktu jest publicznie widoczny, co zapewnia transparentność.

## Zastosowania w rejestrach danych

Zastosowań blockchaina do zapewnienia niezmienności rejestrów jest bardzo wiele. W rejestrach własności nieruchomości blockchain eliminuje możliwość fałszowania dokumentów własności – Gruzja i Estonia już testują takie systemy. W łańcuchu dostaw firmy takie jak Walmart razem z IBM śledzą produkty spożywcze od farmy do sklepu, co umożliwia błyskawiczną identyfikację źródła skażenia. W dokumentacji medycznej blockchain pozwala na niezmienialną historię leczenia, a pacjent sam kontroluje dostęp do danych.

W obszarze certyfikatów i dyplomów MIT eksperymentuje z wydawaniem cyfrowych dyplomów na blockchainie, które można zweryfikować bez kontaktowania się z uczelnią. W e-głosowaniu blockchain umożliwia transparentne i weryfikowalne wyniki, które nie mogą być manipulowane po fakcie.

## Ograniczenia i wyzwania

Blockchain nie jest jednak panaceum. Ma fundamentalne ograniczenie zwane trylematem blockchain: niemożliwe jest jednoczesne osiągnięcie bezpieczeństwa, decentralizacji i skalowalności. Bitcoin przetwarza zaledwie 7 transakcji na sekundę, podczas gdy VISA obsługuje kilkanaście tysięcy. Rozwiązaniami są sieci warstwy drugiej, takie jak Lightning Network, oraz techniki jak sharding.

Istnieje też tak zwany problem Oracle – blockchain gwarantuje niezmienność tylko tego, co jest już w nim zapisane. Jeśli dane wchodzące z zewnątrz są fałszywe, blockchain wiernie i nieodwołalnie utrwali fałszywe informacje. Rozwiązaniem są zdecentralizowane systemy wyroczni, jak Chainlink.

Poważnym problemem jest też konflikt z RODO – prawo do bycia zapomnianym jest trudne do pogodzenia z niezmiennością blockchaina.

## Podsumowanie

Blockchain łączy kryptografię haszowania, hashowanie łańcuchowe, algorytmy konsensusu i decentralizację, tworząc system odporny na manipulacje. Najlepiej sprawdza się tam, gdzie mamy wiele niepowiązanych stron, brak centralnego zaufanego pośrednika i potrzebę transparentności oraz audytowalności historii. To potężne narzędzie, ale wymagające dobrego rozpoznania, czy dany problem rzeczywiście go wymaga.
