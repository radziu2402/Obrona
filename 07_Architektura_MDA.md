# Architektura sterowana modelem (MDA) w projektowaniu systemu informatycznego

## Czym jest MDA i jaka jest jego główna idea

MDA, czyli Model-Driven Architecture, to podejście do projektowania systemów informatycznych zaproponowane przez organizację OMG w 2001 roku. Centralną ideą MDA jest to, że modele – a nie kod źródłowy – są podstawowymi artefaktami inżynierii oprogramowania. System informatyczny jest generowany automatycznie z modeli przez transformacje.

Żeby to zrozumieć, porównajmy z tradycyjnym podejściem: analityk tworzy model UML, a potem programista ręcznie tłumaczy go na kod w Javie czy C#. To tłumaczenie jest powtarzalne, żmudne i podatne na błędy. MDA mówi: niech komputer to zrobi.

## Trzy poziomy modeli

MDA definiuje hierarchię trzech poziomów modeli.

Pierwszy to CIM – Computation Independent Model. Jest to model niezależny od systemu informatycznego, opisujący dziedzinę biznesową: procesy, reguły, wymagania. CIM jest zrozumiały dla ekspertów domenowych – menedżerów, analityków biznesowych – i może być wyrażony przez BPMN, diagramy przypadków użycia czy tekst naturalny. Odpowiada na pytanie: co system ma robić?

Drugi poziom to PIM – Platform Independent Model. Opisuje strukturę i zachowanie systemu w sposób precyzyjny, używając pełnego UML – diagramów klas, sekwencji, stanów, aktywności. Kluczowe jest to, że PIM nie zawiera żadnych szczegółów technologicznych – żadnych adnotacji JPA, żadnych frameworków, żadnych klas specyficznych dla platformy. To czysty model logiczny. Odpowiada na pytanie: jak system działa logicznie?

Trzeci poziom to PSM – Platform Specific Model. To model specyficzny dla konkretnej platformy technologicznej. Zawiera już wszystkie szczegóły: klasy JPA z adnotacjami, konfiguracje Spring, schematy bazy danych. Kluczowa zaleta MDA ujawnia się tutaj: jeden PIM może generować wiele różnych PSM – na przykład PSM dla Javy, PSM dla .NET i PSM dla aplikacji mobilnej. Na końcu z PSM generowany jest kod źródłowy.

## Warstwy meta-modeli – MOF

Żeby modele mogły być przetwarzane przez narzędzia, muszą mieć precyzyjnie zdefiniowaną strukturę. Tu wchodzi MOF – Meta-Object Facility – czyli meta-metamodel, będący standardem OMG. MOF to czterowarstwowa hierarchia: na szczycie jest sam MOF jako meta-metamodel, na poziomie M2 jest metamodel UML – definicja samego UML, na poziomie M1 są modele UML, czyli nasze diagramy klas, na poziomie M0 są rzeczywiste obiekty w pamięci działającego systemu.

Praktyczne znaczenie MOF jest takie, że jeśli model jest zgodny z metamodelem, narzędzie może go automatycznie przetwarzać.

## Transformacje modeli

Sercem MDA są transformacje – mechanizmy przekształcające modele. Wyróżniamy transformacje Model-to-Model, skrótowo M2M, na przykład CIM do PIM czy PIM do PSM, oraz transformacje Model-to-Text, skrótowo M2T, na przykład PSM do kodu Java czy dokumentacji HTML.

ATL – ATLAS Transformation Language – to deklaratywny język transformacji M2M. Programista pisze reguły dopasowania wzorców: jeśli w modelu źródłowym widzę element tego typu, wygeneruj w modelu docelowym element tamtego typu. ATL jest rozwijany przez INRIA i zintegrowany ze środowiskiem Eclipse.

QVT – Query/View/Transformation – to standard OMG dla transformacji. Składa się z trzech języków: QVT-Relations jest deklaratywny i wysokopoziomowy, QVT-Core jest formalny, a QVT-Operational jest imperatywny.

Acceleo to generator kodu M2T zgodny ze standardem OMG. Działa jak szablon: programista pisze wzorzec kodu z miejscami na wstawienie wartości z modelu, a Acceleo iteruje po elementach modelu i generuje kod. Xtext to framework do tworzenia własnych języków dziedzinowych DSL ze zintegrowanym editorem.

## Eclipse Modeling Framework – fundament narzędzi MDA

Ekosystem narzędzi MDA w środowisku Eclipse jest ogromny. EMF – Eclipse Modeling Framework – jest jego fundamentem. Definiuje format Ecore jako implementację MOF. Na bazie EMF zbudowane są: Sirius do tworzenia graficznych notacji dla własnych DSL, Papyrus do modelowania UML i SysML, Acceleo do generowania kodu, ATL do transformacji M2M, Xtext do tworzenia tekstowych DSL z pełną obsługą edytora.

## DSL – języki dziedzinowe

DSL, czyli Domain-Specific Language, to język stworzony dla konkretnej dziedziny. SQL jest DSL dla zapytań do baz danych, HTML jest DSL dla struktury stron webowych. W kontekście MDA często tworzymy własne DSL precyzyjnie dopasowane do domeny klienta.

Zewnętrzne DSL mają własną składnię i parser – Xtext pozwala zdefiniować gramatykę i automatycznie generuje parser, podkreślanie składni i weryfikację. Wewnętrzne DSL są zbudowane na istniejącym języku, na przykład Kotlin DSL czy Groovy DSL, gdzie specjalna składnia jest uzyskiwana przez funkcje wyższego rzędu i lambdy.

## Zalety i ograniczenia MDA

MDA daje kilka istotnych korzyści. Niezależność od platformy jest kluczowa – gdy zmienia się technologia, wystarczy napisać nową transformację, a nie przepisywać cały system. Generowany kod jest spójny i pozbawiony ludzkich błędów implementacyjnych. Model IS dokumentacją – jest zawsze aktualny, bo jest źródłem kodu. Jeden PIM może generować implementacje na wiele platform równocześnie.

Ograniczenia MDA też są realne. Narzędzia są złożone i wymagają czasu nauki. Zła transformacja generuje zły kod – GIGO, garbage in garbage out. Programiści często wolą pisać kod niż modele – jest opór kulturowy. Nie wszystko da się wyrazić w modelach, a ręczne modyfikacje kodu poza cyklem MDA powodują rozjazd między modelem a kodem.

## MDA a Low-Code i AI

Warto wspomnieć, że współczesne platformy Low-Code – jak OutSystems, Mendix czy Appian – to w istocie uproszczone, przystępniejsze MDA. Modele wizualne generują działające aplikacje bez pisania kodu. Różnica polega na tym, że klasyczne MDA jest bardziej ogólne i daje programiście pełną kontrolę nad transformacjami.

Generatywna AI, jak GitHub Copilot czy ChatGPT, może być postrzegana jako nieformalne MDA – z opisu w języku naturalnym generuje kod. Jednak brakuje jej formalnej precyzji modeli.

## Podsumowanie

MDA to systematyczne, formalne podejście, w którym modele są centralnym artefaktem, a kod jest produktem transformacji. Najlepiej sprawdza się w dużych, długo utrzymywanych systemach enterprise, gdzie koszty utrzymania uzasadniają inwestycję w infrastrukturę modelowania. Przyszłość inżynierii oprogramowania leży w automatyzacji od modelu do działającego systemu – czy to przez klasyczne MDA, Low-Code, czy generatywną AI.
