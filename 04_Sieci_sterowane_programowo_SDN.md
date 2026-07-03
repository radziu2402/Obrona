# Koncepcja sieci sterowanych programowo (SDN)

## Czym jest SDN i jaki problem rozwiązuje

SDN, czyli Software-Defined Networking, to sieci sterowane programowo. Żeby zrozumieć, czym jest SDN, trzeba najpierw zrozumieć, co jest nie tak z tradycyjnymi sieciami.

W klasycznej sieci każde urządzenie – router, przełącznik – zawiera zarówno logikę decyzji o tym, gdzie przesłać pakiet, jak i fizyczny mechanizm przesyłania. Innymi słowy, każde urządzenie jest autonomiczne i samodzielnie bierze udział w protokołach routingu, takich jak OSPF czy BGP. Gdy chcemy zmienić politykę sieci, musimy ręcznie konfigurować każde urządzenie osobno – to żmudne, podatne na błędy i trudno skalowalne.

SDN odwraca ten model. Jego kluczową ideą jest separacja płaszczyzny sterowania od płaszczyzny danych. Płaszczyzna sterowania, czyli logika decydowania co robić z pakietem, zostaje przeniesiona z poszczególnych urządzeń do centralnego oprogramowania zwanego kontrolerem SDN. Urządzenia sieciowe zachowują tylko płaszczyznę danych – fizyczne przekazywanie pakietów zgodnie z tablicami otrzymanymi od kontrolera.

Koncepcja SDN powstała w Stanford około 2008 roku, a pionierskim protokołem był OpenFlow opracowany przez Martina Casado i Nicka McKeowna.

## Architektura trójwarstwowa SDN

Architektura SDN składa się z trzech warstw. Najniżej jest warstwa infrastruktury, czyli urządzenia sieciowe – przełączniki i routery, zarówno fizyczne jak i wirtualne – które wykonują jedynie przekazywanie pakietów. Nie mają własnej logiki routingowej. Popularnym przykładem wirtualnego przełącznika SDN jest Open vSwitch.

W środku jest warstwa sterowania, czyli kontroler SDN. To „mózg" całej sieci. Kontroler zbiera informacje o topologii, oblicza ścieżki, instaluje reguły w urządzeniach i odpowiada na żądania aplikacji. Popularni kontrolerzy to OpenDaylight, ONOS oraz lekki Ryu napisany w Pythonie, używany głównie w badaniach.

Na samej górze jest warstwa aplikacji – programy sieciowe komunikujące się z kontrolerem przez tzw. Northbound API, najczęściej REST. Aplikacje mogą realizować funkcje takie jak load balancing, firewall, QoS, monitorowanie lub dynamiczne zarządzanie siecią.

Komunikacja między kontrolerem a urządzeniami odbywa się przez Southbound API, z których najważniejszym jest OpenFlow.

## Jak działa OpenFlow

OpenFlow to protokół, przez który kontroler instaluje reguły w przełącznikach. Każdy przełącznik OpenFlow zawiera tablicę przepływów, gdzie każdy wpis mówi: jeśli pakiet spełnia takie kryteria – na przykład pochodzi z tego adresu IP do tego portu – to wykonaj taką akcję, na przykład przekaż do portu 3 albo odrzuć.

Gdy przychodzi pakiet, który nie pasuje do żadnej reguły, przełącznik może albo odrzucić pakiet, albo wysłać go do kontrolera – to tzw. tryb reaktywny. Kontroler analizuje pakiet, podejmuje decyzję i odsyła regułę do przełącznika. Tryb proaktywny polega na tym, że kontroler z wyprzedzeniem instaluje reguły dla przewidywanych przepływów, eliminując opóźnienie reaktywnej obsługi.

## NFV i relacja do SDN

Warto tutaj wspomnieć o NFV, czyli Network Functions Virtualization, bo SDN i NFV często idą w parze, choć to odrębne koncepcje. NFV polega na zastąpieniu dedykowanego sprzętu sieciowego – firewalli, load balancerów, systemów IDS – oprogramowaniem uruchamianym na standardowych serwerach. Takie wirtualne funkcje sieciowe nazywamy VNF-ami. SDN zarządza siecią, NFV wirtualizuje jej funkcje – razem tworzą elastyczną, programowalną infrastrukturę sieciową.

## Zastosowania w praktyce

W centrach danych SDN umożliwia automatyczne tworzenie sieci wirtualnych, mikrosegmentację bezpieczeństwa i zarządzanie ogromną liczbą maszyn wirtualnych i kontenerów. Rozwiązania takie jak VMware NSX czy Cisco ACI są oparte na tych zasadach.

SD-WAN, czyli Software-Defined WAN, to zastosowanie SDN do sieci rozległych. Inteligentnie zarządza wieloma łączami WAN – MPLS, DSL, 4G, 5G – automatycznie wybierając najlepszą trasę na podstawie polityk jakości usług i kosztów. Firma może mieć wiele połączeń internetowych i SD-WAN samo zdecyduje, którym przesłać ruch wideo, a którym dane transakcyjne.

W sieciach 5G rdzeń sieci jest z natury cloud-native i oparty na zasadach SDN i NFV. Kluczowa funkcjonalność 5G zwana network slicing polega na tworzeniu wirtualnych sieci z gwarantowanymi parametrami – na przykład dedykowany wycinek sieci dla autonomicznych samochodów z bardzo niskim opóźnieniem, a inny dla zwykłych użytkowników.

## Zalety i wady

Zalety SDN są znaczące. Centralne zarządzanie całą siecią z jednego miejsca – jeden interfejs zamiast konfigurowania setek urządzeń. Programowalność przez API umożliwia automatyzację i integrację z systemami orchestracji. Elastyczność – zmiana polityk sieciowych zajmuje sekundy zamiast tygodni. Pełna widoczność ruchu w czasie rzeczywistym. Tańsze urządzenia, bo logika jest w oprogramowaniu, a nie w drogich chipach.

Wady też są istotne. Kontroler to centralny punkt awarii – jeśli padnie, sieć traci zarządzalność. Rozwiązaniem są klastry kontrolerów z replikacją. Bezpieczeństwo samego kontrolera jest krytyczne, bo jego przejęcie przez atakującego daje pełną kontrolę nad siecią. Migracja istniejącej infrastruktury jest kosztowna i skomplikowana. Wymaga nowych kompetencji – sieć staje się bardziej softwarem niż hardwarem.

## Przyszłość SDN

Kierunek, w którym podąża SDN, to Intent-Based Networking. Zamiast konfigurować jak sieć ma działać, administrator wyraża intencje – co sieć ma osiągnąć – a system sam tłumaczy je na konfigurację, weryfikuje, czy są realizowane, i koryguje odchylenia. To następny krok automatyzacji.

Język P4 pozwala programować sposób przetwarzania pakietów bezpośrednio na poziomie sprzętu sieciowego, usuwając ograniczenia OpenFlow.

## Podsumowanie

SDN to rewolucyjna zmiana paradygmatu w zarządzaniu sieciami. Separacja sterowania od danych, centralny kontroler i otwarte API tworzą sieć bardziej elastyczną, programowalną i łatwiejszą w zarządzaniu. SDN jest dziś standardem w centrach danych, sieciach 5G i korporacyjnych WAN, a jego ewolucja w kierunku Intent-Based Networking dąży do sieci, które konfigurują się i optymalizują same.
