# Metody i narzędzia wykorzystywane w opisywaniu procesów biznesowych

## Czym jest proces biznesowy i po co go modelować

Proces biznesowy to sekwencja powiązanych działań lub zadań, które razem prowadzą do dostarczenia wartości – produktu lub usługi – klientowi. Modelowanie procesów biznesowych, znane pod skrótem BPM od Business Process Management, to tworzenie graficznych lub formalnych reprezentacji tych procesów.

Dlaczego w ogóle to robimy? Po pierwsze, żeby zrozumieć jak organizacja działa w rzeczywistości – tak zwany model AS-IS. Po drugie, żeby zaprojektować ulepszone procesy – model TO-BE. Po trzecie, żeby stworzyć wspólny język między ekspertami biznesowymi a informatykami, bo te dwie grupy często mówią różnymi językami. Po czwarte, modelowanie procesów jest podstawą do ich automatyzacji – żeby system informatyczny mógł wykonać proces, musi on być precyzyjnie opisany. Wreszcie, modele pomagają identyfikować wąskie gardła, nadmiarowe kroki i miejsca do optymalizacji.

## BPMN – de facto standard branżowy

Najważniejszą i najpowszechniej stosowaną notacją jest BPMN, czyli Business Process Model and Notation. Jest utrzymywana przez organizację OMG – Object Management Group – i aktualna wersja 2.0 pochodzi z 2011 roku. BPMN jest dziś de facto standardem modelowania procesów zarówno w świecie biznesu jak i IT.

Siłą BPMN jest to, że jest jednocześnie zrozumiała dla osób biznesowych, ale wystarczająco precyzyjna, żeby można było z niej generować wykonywalny kod dla silników procesów.

BPMN składa się z kilku kategorii elementów. Flow objects, czyli obiekty przepływu, to serce modelu – zdarzenia, zadania i bramki. Zdarzenia symbolizowane okręgami mogą być startowe, pośrednie i końcowe. Zdarzenie może być wyzwolone przez odebranie wiadomości, upływ czasu, błąd czy sygnał.

Zadania, symbolizowane prostokątami z zaokrąglonymi rogami, reprezentują jednostkowe prace do wykonania. Zadania mogą być ręczne, automatyczne, wysyłające wiadomość, skryptowe i wiele innych.

Bramki, symbolizowane rombami, modelują rozgałęzienia i łączenia przepływu. Bramka ekskluzywna XOR wyznacza ścieżkę warunkową – tylko jedna z alternatyw jest wybierana, jak klasyczny if-else. Bramka równoległa AND uruchamia wszystkie ścieżki jednocześnie, co modeluje równoległość. Bramka inkluzywna OR pozwala na wybór jednej lub wielu ścieżek.

Swimlanes, czyli tory pływackie, dzielą diagram na poziome lub pionowe pasy przypisane uczestnikom – działom, systemom, rolom. Pool reprezentuje całego uczestnika, a Lane to rola wewnątrz uczestnika. Granica między dwoma poolami to granica organizacyjna, a komunikacja między nimi odbywa się przez message flow, czyli przepływ wiadomości.

Artefakty to elementy dodatkowe: obiekty danych pokazują jakie informacje przepływają przez proces, a adnotacje tekstowe pozwalają dodawać wyjaśnienia.

BPMN 2.0 dodał formalną semantykę wykonania – modele BPMN można bezpośrednio wykonywać na silnikach procesów, takich jak Camunda czy Activiti, bez ręcznego programowania.

## UML w modelowaniu procesów

UML, czyli Unified Modeling Language, to ogólny język modelowania systemów obiektowych, ale kilka jego diagramów świetnie nadaje się do opisu procesów. Diagram aktywności jest najbliższy BPMN – modeluje przepływ sterowania przez akcje, decyzje i rozgałęzienia. Też obsługuje swimlanes do przypisywania czynności do ról. Jest jednak mniej bogaty semantycznie niż BPMN – nie ma na przykład tak rozbudowanej typologii zdarzeń. Zaletą jest integracja z resztą modelu UML – diagram aktywności może być powiązany z diagramem klas czy sekwencji, co daje spójny obraz systemu.

Diagram przypadków użycia opisuje co system robi z perspektywy zewnętrznej – jakie funkcje oferuje i kto z nich korzysta. To dobry punkt wyjścia do identyfikacji procesów.

## EPC – Event-driven Process Chain

EPC to notacja stworzona przez Augusta-Wilhelma Scheera i stosowana głównie w kontekście systemu SAP. Procesy opisywane są naprzemiennie przez zdarzenia i funkcje – zdarzenie reprezentuje stan systemu i wyzwala funkcję, funkcja wykonuje działanie i generuje nowe zdarzenie. Łączniki AND, OR i XOR modelują rozgałęzienia. EPC jest podstawą metodyki ARIS i szeroko stosowany w Europie, szczególnie w projektach wdrożeń SAP.

## Schematy blokowe

Najprostszą notacją są schematy blokowe, znane chyba każdemu. Prostokąt to czynność, romb to decyzja, strzałki to przepływ. Są universalne i zrozumiałe dla wszystkich, ale nie mają standaryzowanej semantyki, co utrudnia automatyzację, i nie radzą sobie dobrze ze złożonymi procesami z wieloma uczestnikami i zdarzeniami.

## DMN – Decision Model and Notation

Warto wspomnieć o DMN – Decision Model and Notation, bo często stosuje się go razem z BPMN. DMN jest przeznaczony do modelowania decyzji biznesowych w postaci tabel reguł. Gdy w procesie BPMN mamy zadanie podjęcia decyzji – na przykład czy zatwierdzić kredyt – szczegóły tej logiki decyzyjnej możemy opisać w DMN jako tablicę reguł. Dzięki temu model BPMN pozostaje czytelny, a złożona logika decyzyjna jest oddzielona.

## Narzędzia i silniki BPMN

W praktyce modele procesów tworzy się w specjalistycznych narzędziach. Camunda Modeler to popularne, darmowe narzędzie do tworzenia modeli BPMN, DMN i Form. Bizagi Modeler jest bezpłatny do użytku osobistego i ma przyjazny interfejs. Signavio to zaawansowana platforma chmurowa dla korporacji.

Silniki BPMN, czyli BPM Suite, to oprogramowanie, które potrafi wykonywać modele BPMN jako prawdziwy kod. Camunda Platform jest liderem open source. Activiti to lekki silnik Java. Bonita BPM oferuje podejście low-code. Dzięki silnikom zmiana procesu biznesowego może być tak prosta jak zmiana modelu graficznego – nie trzeba przepisywać kodu aplikacji.

## Process Mining

Ciekawą techniką komplementarną do modelowania jest process mining – eksploracja procesów. Na podstawie logów systemowych, gdzie zapisane są zdarzenia z timestampami i identyfikatorami spraw, algorytmy automatycznie odkrywają, jak procesy naprawdę przebiegają. Można to porównać z modelem AS-IS, żeby zobaczyć odchylenia, albo weryfikować, czy wdrożony model BPMN jest faktycznie przestrzegany. Narzędzia takie jak Celonis czy ProM są używane przez duże korporacje do ciągłego doskonalenia procesów.

## Podsumowanie

Modelowanie procesów biznesowych to niezbędny element analizy i projektowania systemów informatycznych. BPMN 2.0 jest dziś standardem – łączy czytelność dla biznesu z precyzją formalną wystarczającą do automatyzacji. W pełnym ekosystemie BPM stosuje się kombinację BPMN dla przepływów procesów, DMN dla decyzji i CMMN dla przypadków adaptacyjnych. Narzędzia process mining zamykają pętlę ciągłego doskonalenia, weryfikując modele z rzeczywistością systemową.
