# Modele cyklu życia oprogramowania

## Czym jest cykl życia oprogramowania

Cykl życia oprogramowania, czyli SDLC od Software Development Life Cycle, obejmuje wszystkie etapy tworzenia oprogramowania od pomysłu do wycofania z użytku. Model cyklu życia definiuje, w jakiej kolejności i w jaki sposób te etapy są realizowane.

Ogólne fazy SDLC to: analiza wymagań, projektowanie systemu, implementacja, testowanie, wdrożenie i utrzymanie. Każdy model decyduje, czy fazy te wykonywane są raz, wiele razy, czy nakładają się na siebie.

Wybór modelu ma ogromne znaczenie praktyczne, bo wpływa na planowanie czasu i zasobów, zarządzanie ryzykiem, sposób komunikacji z klientem i ostateczną jakość produktu.

## Model kaskadowy – Waterfall

Waterfall to najstarszy i najprostszy model, opisany przez Winstona Royce'a w 1970 roku. Fazy wykonywane są sekwencyjnie – jak wodospad, stąd nazwa. Wymagania są zbierane, potem następuje projektowanie, potem implementacja, testowanie i wdrożenie. Każda faza musi być zakończona przed przejściem do następnej.

Model kaskadowy ma pewne zalety: jest prosty i zrozumiały, dobrze się dokumentuje, łatwy do zarządzania przez wyraźne kamienie milowe. Sprawdza się gdy wymagania są dobrze znane i stabilne od początku – na przykład w projektach rządowych czy wojskowych z precyzyjną specyfikacją.

Wady są jednak poważne. Jest sztywny – zmiana wymagań po fazie analizy kosztuje ogromnie. Błędy wykrywane są dopiero na etapie testowania, kiedy ich naprawa jest najdroższa. Klient widzi działający produkt dopiero na samym końcu. A w praktyce wymagania zawsze się zmieniają – Waterfall nie odzwierciedla realiów większości projektów.

## Model V

Model V to rozszerzenie Waterfall z silnym naciskiem na testowanie. Każdemu etapowi tworzenia odpowiada symetrycznie etap testowania. Wymaganiom biznesowym odpowiadają testy akceptacyjne planowane już na początku. Wymaganiom systemowym odpowiadają testy systemowe. Projektowaniu architektury odpowiadają testy integracyjne. Szczegółowemu projektowaniu odpowiadają testy jednostkowe pisane równolegle.

Zaletą jest wczesne planowanie testów i ścisłe powiązanie wymagań z testami, co ogranicza ryzyko niespełnionych wymagań. Wada jest taka sama jak Waterfall – wciąż sekwencyjny, brak elastyczności.

## Model spiralny Boehma

Spiralny model Boehma z 1986 roku jest szczególnie interesujący, bo kładzie kluczowy nacisk na analizę ryzyka. W każdej iteracji – każdym obrocie spirali – wykonywane są cztery czynności: ustalenie celów i wymagań, identyfikacja i redukcja ryzyka przez prototypy i analizy, tworzenie i weryfikacja produktu, a na końcu planowanie następnej iteracji.

To podejście jest szczególnie odpowiednie dla dużych, innowacyjnych projektów, gdzie ryzyko techniczne lub biznesowe jest wysokie. Wadą jest złożoność zarządzania i konieczność posiadania ekspertów od zarządzania ryzykiem.

## Scrum – najpopularniejsza metodologia Agile

Scrum to dziś dominująca metodologia w wytwarzaniu oprogramowania, będąca konkretną implementacją zasad Agile. Opiera się na krótkich, timeboxed iteracjach zwanych Sprintami, trwających od jednego do czterech tygodni.

W Scrumie wyróżniamy trzy role. Product Owner odpowiada za produkt – definiuje wymagania jako User Stories, priorytetyzuje Product Backlog i decyduje co trafia do kolejnego Sprintu. Scrum Master jest sługą zespołu – usuwa przeszkody, dba o przestrzeganie Scruma i prowadzi ceremonie, ale nie zarządza ludźmi. Development Team to interdyscyplinarny, samoorganizujący się zespół – zazwyczaj pięć do dziewięciu osób.

Artefakty Scruma to Product Backlog – lista wszystkich wymagań produktu, Sprint Backlog – podzbiór wybrany do realizacji w danym Sprincie, oraz Increment – działający, potencjalnie wdrażalny produkt po każdym Sprincie.

Ceremonie Scruma strukturyzują Sprint. Sprint Planning na początku – zespół wybiera elementy z backlogu i planuje jak je zrealizować. Daily Scrum to codzienny 15-minutowy stand-up – trzy pytania: co zrobiłem wczoraj, co planuję dziś, co mi przeszkadza. Sprint Review na końcu – demonstracja Incrementu interesariuszom, zebranie feedbacku. Sprint Retrospective – refleksja nad procesem, co można poprawić.

Definition of Done to kluczowe pojęcie Scruma – lista kryteriów, które musi spełniać każdy element, żeby uznać go za ukończony: code review, testy jednostkowe, dokumentacja, wdrożone na środowisko testowe.

Scrum świetnie sprawdza się przy ewoluujących wymaganiach i angażowanym kliencie. Wadą jest trudność skalowania na duże organizacje – tu stosuje się frameworki jak SAFe, LeSS lub Nexus.

## Kanban

Kanban to metodologia oparta na wizualizacji przepływu pracy i ograniczaniu pracy w toku, czyli WIP – Work In Progress. Praca jest reprezentowana na tablicy podzielonej na kolumny: na przykład Backlog, Todo, In Progress, Review, Done. Karty przesuwają się przez kolumny.

Kluczową zasadą jest WIP limit – każda kolumna ma maksymalną liczbę kart, jakie mogą w niej przebywać jednocześnie. Jeśli kolumna jest pełna, nikt nie może zacząć nowej pracy w poprzedniej kolumnie, dopóki coś nie przejdzie dalej. To ujawnia wąskie gardła i wymusza ich rozwiązanie.

Kanban jest systemem pull, a nie push – praca jest wciągana do systemu, gdy jest miejsce, nie wpychana. Metryki Kanbanu to Lead Time od momentu wejścia zadania do systemu do jego ukończenia, Cycle Time od momentu rozpoczęcia pracy do ukończenia, oraz Throughput czyli ilość zadań kończonych w jednostce czasu.

Kanban dobrze sprawdza się w maintenance, helpdesk i ciągłym dostarczaniu.

## XP – Extreme Programming

XP to metodologia kładąca nacisk na praktyki techniczne. TDD – Test-Driven Development – polega na pisaniu testu przed kodem. Pair Programming – dwie osoby pracują razem przy jednym komputerze, jedna pisze kod, druga recenzuje na bieżąco. Continuous Integration – integracja kodu wielokrotnie dziennie z automatycznym buildem i testami. Collective Code Ownership – cały zespół odpowiada za cały kod, każdy może modyfikować każdą część. Refactoring – ciągłe doskonalenie struktury kodu bez zmiany jego zachowania.

## DevOps i CI/CD

DevOps to kultura i zestaw praktyk łączących Development i Operations. Kluczowym elementem jest pipeline CI/CD. Continuous Integration polega na automatycznym buildzie i testach przy każdym commicie do repozytorium. Continuous Delivery dodaje automatyczne wdrożenie na środowisko stagingowe, z manualnym zatwierdzeniem przed produkcją. Continuous Deployment idzie o krok dalej – każdy commit trafia automatycznie na produkcję.

Infrastruktura jako kod oznacza, że konfiguracja serwerów jest przechowywana w repo i zarządzana narzędziami jak Terraform czy Ansible. Monitorowanie i alertowanie zamyka pętlę feedback, pozwalając szybko reagować na problemy produkcyjne.

## Podsumowanie

Wybór modelu cyklu życia zależy od stabilności wymagań, rozmiaru projektu, dostępności klienta i kultury organizacji. Waterfall i V-Model sprawdzają się przy stabilnych, dobrze znanych wymaganiach. Model spiralny dla dużych, ryzykownych projektów. Scrum dominuje w biznesowych projektach z ewoluującymi wymaganiami. Kanban dla ciągłego przepływu pracy. DevOps i CI/CD stają się standardem automatyzacji, skracając czas od pomysłu do produkcji do minut lub godzin. Trendem jest łączenie elementów – Scrumban, Scaled Agile – dopasowane do konkretnych potrzeb organizacji.
