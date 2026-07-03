# Zastosowanie metod NLP w interakcji człowiek-komputer

## Czym jest NLP i jego rola w HCI

NLP – Natural Language Processing – to przetwarzanie języka naturalnego, dziedzina AI zajmująca się automatyczną analizą, rozumieniem i generowaniem języka mówionego lub pisanego przez komputer. HCI – Human-Computer Interaction – to dziedzina badająca sposoby, w jakie ludzie wchodzą w interakcję z systemami komputerowymi.

Połączenie NLP z HCI to jeden z najbardziej transformatywnych kierunków współczesnej informatyki. Zamiast uczyć użytkownika języka komputera – formularzy, komend, menu – komputer uczy się języka człowieka. To fundamentalna zmiana paradygmatu interakcji.

Mówimy dziś do smartfonów i mówią do nas. Piszemy w języku naturalnym do chatbotów i dostajemy sensowne odpowiedzi. Asystenci AI pomogają nam pisać e-maile, kod, eseje. To wszystko jest możliwe dzięki NLP.

## Podstawowe techniki NLP

Zanim przejdziemy do zastosowań, warto omówić podstawowe techniki przetwarzania języka.

Tokenizacja polega na podziale tekstu na jednostki – tokeny. W klasycznym podejściu tokeny to słowa. W nowoczesnych modelach używa się tokenizacji subword, gdzie słowa dzielone są na pod-słowa. Algorytm BPE – Byte Pair Encoding – iteracyjnie łączy najczęstsze pary znaków. Pozwala to obsługiwać słowa, których model nie widział w treningu.

Reprezentacja słów jako wektorów jest kluczowa. Word2Vec to model neurowy z 2013 roku, który uczy gęstych reprezentacji słów. Jego piękna właściwość: wektor dla słowa „król" minus wektor „mężczyzna" plus wektor „kobieta" daje wektor bliski słowu „królowa". To dowód, że model nauczył się semantycznych relacji. GloVe od Stanforda uczy reprezentacji na podstawie globalnych statystyk współwystępowania słów.

Kontekstowe embeddingi to nowsze podejście – to samo słowo ma różną reprezentację zależnie od kontekstu, co odpowiada naturalnej wieloznaczności języka. BERT i GPT generują takie kontekstowe reprezentacje.

## Rozpoznawanie mowy – ASR

ASR – Automatic Speech Recognition – to konwersja mowy na tekst, pierwsza warstwa każdego asystenta głosowego.

Klasyczne systemy ASR miały trójwarstwową architekturę: model akustyczny zamieniał sygnał audio na fonemy, model języka oceniał prawdopodobieństwo sekwencji słów, dekoder łączył oba. Nowoczesne systemy end-to-end trenują jedną sieć bezpośrednio od audio do tekstu.

Whisper, opracowany przez OpenAI, to przykładowy nowoczesny model end-to-end. Trenowany na 680 tysiącach godzin audio z internetu, obsługuje 99 języków, jest robustny na szumy i akcenty. Architektura to enkoder-dekoder oparty na Transformerze. Co ważne, Whisper jest modelem open-source i dostępny lokalnie.

Wav2Vec 2.0 od Facebook używa self-supervised learning – najpierw uczy się na dużych ilościach audio bez transkrypcji, a dopiero potem dostrajany jest na małym zbiorze z etykietami. To umożliwia tworzenie ASR dla języków z małą liczbą danych treningowych.

## Synteza mowy – TTS

TTS – Text-to-Speech – to konwersja tekstu na mowę, ostatnia warstwa asystenta głosowego.

Tacotron 2 od Google to dwuetapowy model: sekwencja znaków to mel-spektrogram, a następnie WaveNet lub WaveGlow konwertuje spektrogram na falę dźwiękową. Głos brzmi naturalnie, z odpowiednim rytmem i intonacją.

FastSpeech 2 jest znacznie szybszy, bo przetwarza sekwencje równolegle zamiast autoregresywnie. VITS łączy oba etapy w jedną sieć end-to-end.

VALL-E od Microsoft z 2023 roku potrafi klonować głos z zaledwie trzech sekund próbki – generuje mowę zachowując cechy głosu, emocje i akustykę otoczenia z próbki. To demonstracja zarówno niesamowitych możliwości jak i zagrożeń deepfake audio.

## NLU – rozumienie intencji i ekstrakcja słotów

NLU – Natural Language Understanding – to serce asystentów zadaniowych. Gdy użytkownik mówi „Zarezerwuj mi lot do Warszawy na piątek o 14:00 w klasie biznes", system musi wykonać dwa zadania.

Intent detection to wykrycie intencji – co użytkownik chce zrobić. W tym przypadku intencją jest BOOK_FLIGHT. To jest problem klasyfikacji tekstu. Modele oparte na BERT fine-tuned na zbiorach danych intencji osiągają bardzo wysoką dokładność.

Slot filling to wyekstrahowanie parametrów – Named Entity Recognition. System musi wykryć: cel podróży WARSAW, datę FRIDAY, czas 14:00, klasę BUSINESS. To sekwencyjne etykietowanie – model przypisuje etykietę każdemu tokenowi. Popularne podejście to BiLSTM z CRF na wyjściu, albo BERT-based sequence labeler.

Połączenie intent detection i slot filling tworzy strukturyzowane rozumienie wypowiedzi, które można przekazać do systemu rezerwacji. Framework Rasa Open Source jest popularnym narzędziem open-source do budowania takich pipeline'ów NLU dla asystentów zadaniowych.

## Zarządzanie dialogiem

Asystent głosowy to nie jedno pytanie i odpowiedź, lecz wieloturowa rozmowa. Zarządzanie dialogiem śledzi stan rozmowy i decyduje, co powiedzieć dalej.

Systemy oparte na formularzach mają zdefiniowane sloty do wypełnienia – rezerwacja lotu wymaga lotu docelowego, daty, godziny, klasy. Asystent pyta o brakujące informacje i wypełnia formularz po kolei.

Systemy oparte na historiach, stosowane w Rasie, uczą się przez przykłady pełnych rozmów. Polityki dialogu – Rule Policy dla prostych zasad, TED Policy oparta na Transformerach dla bardziej złożonych interakcji.

## Duże modele językowe i ChatGPT

Transformery, wprowadzone w 2017 roku w artykule „Attention is All You Need", zrewolucjonizowały NLP. Mechanizm self-attention pozwala każdemu tokenowi „patrzeć" na wszystkie inne tokeny w sekwencji jednocześnie, co umożliwia modelowanie długodystansowych zależności, niemożliwych dla RNN.

BERT – Bidirectional Encoder Representations from Transformers – trenowany przez Google, uczy się reprezentacji przez maskowanie losowych tokenów i przewidywanie ich. Dwukierunkowość oznacza, że każdy token jest reprezentowany przez kontekst zarówno z lewej jak i prawej strony.

GPT – Generative Pretrained Transformer – trenowany przez OpenAI, jest modelem autoregresywnym – przewiduje następny token na podstawie poprzednich. Każda kolejna wersja była radykalnie większa: GPT-3 ma 175 miliardów parametrów.

ChatGPT to GPT-4 dostrojony przez RLHF – Reinforcement Learning from Human Feedback. Ludzie oceniali jakość odpowiedzi modelu, a te oceny były sygnałem do dalszego uczenia. Efektem jest model, który nie tylko generuje spójny tekst, ale aktywnie stara się być pomocny, bezpieczny i szczery.

ChatGPT zmienił paradygmat interakcji człowiek-komputer. Interfejs jest swobodna rozmowa w języku naturalnym, bez konieczności uczenia się żadnych komend ani formularzy. Użytkownik może opisać problem własnymi słowami i dostać użyteczną odpowiedź.

## RAG – wzbogacanie modeli wiedzą

Duże modele językowe mają wiedzę zamrożoną w czasie treningu i mogą halucynować – generować pewne, ale nieprawdziwe odpowiedzi. RAG – Retrieval-Augmented Generation – rozwiązuje ten problem.

W RAG zapytanie użytkownika jest zamieniane na wektor przez model embeddingowy. W bazie danych wektorowej szukane są najbliższe wektory – odpowiadające im fragmenty dokumentów są kontekstem. LLM otrzymuje oryginalne pytanie plus kontekst i generuje odpowiedź ugruntowaną w dostarczonych danych. Dzięki temu model może odpowiadać na pytania o dokumenty firmowe, aktualne informacje czy specjalistyczną wiedzę, bez konieczności ponownego trenowania.

## Asystenci głosowi i wyszukiwarki

Siri od Apple, Google Assistant, Amazon Alexa i Cortana od Microsoft – wszystkie działają na tym samym pipeline: ASR zamienia mowę na tekst, NLU wykrywa intencję i słoty, menedżer dialogu decyduje o akcji, system wykonuje akcję lub generuje odpowiedź przez NLG, TTS odczytuje odpowiedź.

Google w 2019 roku wdrożył BERT do wyszukiwarki, co radykalnie poprawiło rozumienie złożonych zapytań – szczególnie tych z przyimkami i relacjami. Zamiast dopasowywania słów kluczowych, Google rozumie semantykę zapytania.

Semantic search, wyszukiwanie semantyczne, polega na zamianie zapytania na wektor przez model embeddingowy i wyszukiwaniu dokumentów o podobnych wektorach. To coraz częstsze uzupełnienie lub zastąpienie klasycznego wyszukiwania słów kluczowych.

GitHub Copilot używa modelu Codex, specjalizacji GPT wytrenowanej na kodzie, do generowania kodu z komentarzy, dokumentacji lub innych kontekstów. Programowanie przez dialog staje się rzeczywistością.

## Podsumowanie

NLP transformuje interakcję człowiek-komputer z klikania i formularzy w naturalną rozmowę. Pipeline asystenta głosowego łączy ASR, NLU, zarządzanie dialogiem, NLG i TTS. Duże modele językowe, BERT i GPT, fundamentalnie zmieniły możliwości przetwarzania języka. RAG łączy wiedzę zewnętrzną z możliwościami generatywnymi LLM. Wyzwaniami pozostają halucynacje LLM, wielojęzyczność, prywatność danych głosowych i wieloznaczność języka. Przyszłość to multimodalne interfejsy łączące mowę, wzrok i gesty w jednym, naturalnym doświadczeniu użytkowym.
