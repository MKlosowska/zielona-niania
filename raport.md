# Raport projektu LP z AI i analityką

## Informacje o projekcie

| Pole | Odpowiedź |
|---|---|
| Nazwa projektu | Zielona Niania – hotel i opieka nad roślinami |
| Autorzy | Monika Kłosowska, Marta Kreis |
| Publiczny adres LP | https://mklosowska.github.io/zielona-niania/ |
| Data i zakres testów | 24.11.2026 – testy funkcjonalne LP (według wcześniejszego raportu); 01.12.2026 – testy dataLayer, GTM, GA4, zgód i walidacji oraz aktualizacja wyglądu LP; 08.12.2026 – eksploracje GA4, publikacja GTM v3, testy Realtime poza Preview i sześć prób UTM; 15.12.2026 – ponowny odczyt lejka i kliknięć CTA oraz kontrola transmisji przed pierwszą decyzją o zgodzie. |
| Numer finalnej wersji GTM | Wersja 3 „P1 – GA4, zdarzenia i kontrola zgód”, opublikowana 08.12.2026; kontener `GTM-MCNXR86T`. Eksport: `gtm/GTM-MCNXR86T_v3.json`. Jest to wersja po spotkaniu 3; numer finalnej wersji całego projektu zostanie uzupełniony po wdrożeniu Meta i Clarity. |
| Usługa GA4 i strumień | Zielona Niania – GA4; Zielona Niania – Web; identyfikator pomiaru `G-J7C554WSJV`. |
| Źródło danych Meta | Zielona Niania – Meta Pixel, ID `1671263464776708`; utworzony 08.12.2026. Tag PageView zapisano w obszarze roboczym GTM, jeszcze bez testu i publikacji. |
| Projekt Clarity | Do uzupełnienia – spotkanie 4. |
| Użyty CMP | Cookiebot, zintegrowany przez GTM i Google Consent Mode. |
| Użyte narzędzia AI | ChatGPT – opracowanie treści, wsparcie przy budowie LP, diagnostyka pomiaru i dokumentacja. |

## 1 Brief i struktura LP

**Brief:** Zielona Niania to fikcyjna lokalna usługa opieki nad roślinami doniczkowymi na czas urlopu lub delegacji. Odbiorcą jest właściciel roślin, który planuje wyjazd i nie ma zaufanej osoby do ich pielęgnacji. Planowane źródła wejść to Instagram, Facebook i grupy miłośników roślin. Obietnicą jest możliwość uzyskania bezpłatnej wyceny indywidualnie dopasowanej opieki, z opcjonalnym Roślinnym SPA i fotorelacjami. Główna obiekcja dotyczy bezpieczeństwa cennych okazów i ryzyka przenoszenia szkodników. Odpowiadamy na nią opisem przeglądu zdrowia, kwarantanny i indywidualnych warunków pielęgnacji. Główne CTA „Zamów darmową wycenę” prowadzi z hero i sekcji oferty do tego samego formularza.

Za sukces demonstracji uznajemy poprawną walidację trzech wymaganych pól: fikcyjnego adresu e-mail, całkowitej liczby roślin od 1 do 200 i wyboru pakietu (hotel lub hotel + SPA). Następnie pojawia się komunikat „Demonstracja zakończona — dane nie zostały wysłane”, przycisk zostaje zablokowany, a do dataLayer trafia jeden `lead_success` z `form_id=lead-form` na wyświetlenie strony. Nie oznacza to rzeczywistego zgłoszenia ani pozyskania klienta. Treści pól nie są przekazywane w zdarzeniach analitycznych.

**Makieta i uzasadnienie kolejności sekcji:** Nagłówek i hero przedstawiają usługę, problem odbiorcy i główne CTA. Sekcja oferty (`oferta`) odpowiada na obiekcje i przedstawia korzyści oraz drugie CTA. Sekcja „Jak to działa” porządkuje proces w trzech krokach. Formularz zamyka ścieżkę użytkownika. Stopka zawiera informację o fikcyjnej usłudze, źródło grafiki, narzędzia pomiarowe i ustawienia prywatności. Usunięto rozbudowany żółty pasek informacyjny, aby zwiększyć ilość miejsca na właściwą ofertę, szczególnie na telefonie. Informacje wymagane w projekcie pozostają w stopce i przy formularzu. Makieta dokumentuje wcześniejszy układ, przed usunięciem paska.

![Makieta LP](dowody/S1_makieta.png)

*Dowód S1_makieta.png: przedstawia koncepcję układu desktop i mobile, odtworzoną na podstawie struktury LP; nie jest dowodem działania wdrożonej strony ani pomiaru.*

**Źródła grafik i innych materiałów:** Własna ilustracja wektorowa `assets/roslina.svg`, przygotowana na potrzeby projektu. Treści opracowano z pomocą AI i dostosowano do fikcyjnej oferty. Inspiracją tematyczną był hotel dla roślin Schroniska dla Roślin (https://schroniskodlaroslin.com/wydarzenia/hotel-dla-roslin/); szczegółowej treści tej strony nie udało się potwierdzić podczas aktualizacji briefu (HTTP 403). Nie kopiowano jej tekstów ani identyfikacji wizualnej.

## 2 Decyzje dotyczące pracy z AI

Polecenia przedstawiono w formie istotnych fragmentów lub skrótów, zgodnie z wcześniejszym briefem, raportem i przebiegiem prac.

| Obszar | Polecenie lub jego istotny fragment | Propozycja AI | Wasza decyzja i uzasadnienie | Sposób sprawdzenia |
|---|---|---|---|---|
| Struktura lub treść | Napisz nagłówek, propozycję wartości i zdanie zbijające obiekcję dotyczącą powierzenia cennych roślin obcej osobie. | „Oaza luksusu dla Twoich fotosyntetyzujących przyjaciół!” i gwarancja absolutnego bezpieczeństwa. | Wybrano prostszy nagłówek odnoszący się do urlopu. Usunięto niepotwierdzone deklaracje ubezpieczenia i gwarancji; opisano przegląd zdrowia i indywidualną opiekę. | Porównanie treści w `index.html` z briefem i formularzem; widok LP. |
| Budowa lub UX | Przygotuj formularz HTML/JS z walidacją, obsługą klawiaturą i bez rzeczywistej wysyłki danych. | Standardowy formularz GET z walidacją HTML5 (według wcześniejszego raportu). | Zastosowano `novalidate`, `preventDefault()`, własne komunikaty błędów, fokus pierwszego błędnego pola i blokadę po sukcesie. Zrezygnowano z wysyłki GET, która mogłaby umieścić dane w URL. | Test błędnych i poprawnych danych, kontrola dataLayer; `S3_negatywny_test.png`, `S2_dataLayer.png`. |
| Budowa lub UX – poprawka | Czy żółty pasek informacyjny jest wymagany i czy można przenieść informację do stopki? | Usunięcie paska z HTML i CSS przy zachowaniu wymaganych informacji oraz przycisku ustawień prywatności. | Przyjęto zmianę, ponieważ pasek zajmował znaczną część widoku mobilnego. Zachowano identyfikator `footer-consent-btn` i treść ostrzeżenia przy formularzu. | Kontrola wyglądu desktop i mobile; po publikacji ponowne sprawdzenie otwierania Cookiebot ze stopki. |
| Pomiar lub diagnostyka | Jak skonfigurować i sprawdzić GA4 w GTM tak, aby zdarzenia nie były wysyłane bez zgody analitycznej i nie powielały się? | Integracja Cookiebot, reguła aktualizacji zgody, osobne tagi GA4, dodatkowy wymóg `analytics_storage`, kontrola Preview, DebugView i Network. | Przyjęto podstawowy wariant Consent Mode; wyłączono automatyczny pomiar interakcji z formularzem, aby nie dublować własnego `form_start`. Usunięto dodatkowy tag Google uruchamiany na Initialization – All Pages. | Po zmianie powtórzono próbę pozytywną i próbę odmowy; sprawdzono odbiór `generate_lead`, blokadę tagu CTA i brak żądań `collect` w teście odmowy. |

**Przykład odrzuconej lub poprawionej propozycji AI:** Zamiast gwarantować absolutne bezpieczeństwo roślin, opisano konkretne elementy fikcyjnej oferty. Zamiast rozbudowanego górnego banera wybrano krótką informację w stopce, bez rezygnacji z transparentności projektu. W pomiarze pozostawiono jeden właściwy tag Google dla GA4, uruchamiany po zgodzie analitycznej.

## 3 Słownik zdarzeń

Konfiguracja GA4 poniżej została przetestowana w GTM Preview i opublikowana w wersji 3 kontenera. Odbiór wszystkich pięciu wymaganych zdarzeń sprawdzono również w GA4 Realtime podczas prób poza Preview (08.12.2026). Wdrożenie Meta rozpoczęto na spotkaniu 4; tag PageView zapisano w obszarze roboczym GTM, ale nie przetestowano go ani nie opublikowano.

| Zachowanie | Sygnał źródłowy lub reguła GTM | GA4 | Meta | Parametry i częstotliwość |
|---|---|---|---|---|
| Wyświetlenie LP | `CE – consent update` (`cookie_consent_update`), tag `GA4 – Google tag` | `page_view` | `PageView` (tag zapisany, nieopublikowany) | Standardowe parametry GA4, m.in. `page_location`; inicjalizacja tagu Google raz na wyświetlenie strony po zgodzie analitycznej. |
| Kliknięcie CTA | `cta_click`; reguła `CE – cta_click` | `cta_click` | — | `cta_location=hero` lub `oferta`; raz na rzeczywiste kliknięcie. |
| Widoczność oferty | `EV – section_view`, Element Visibility, ID `oferta`, min. 50% widoczności przez 2000 ms | `section_view` | — | `section_id=oferta`; maksymalnie raz na wyświetlenie strony. |
| Rozpoczęcie formularza | `form_start`; reguła `CE – form_start` | `form_start` | — | `form_id=lead-form`; pierwsza zmiana wartości pola, raz na wyświetlenie strony. |
| Poprawny sukces demonstracji | `lead_success`; reguła `CE – lead_success` | `generate_lead` | `Lead` (plan) | `form_id=lead-form`; najwyżej raz na wyświetlenie strony, po poprawnej walidacji. |

W GTM zastosowano zmienną stałą `CONST – GA4 ID` oraz zmienne warstwy danych `DLV – cta_location` i `DLV – form_id`. Wszystkie tagi GA4 wymagają `analytics_storage`. Cookiebot działa na Consent Initialization – All Pages; początkowe stany zgód analitycznych i reklamowych są `denied`, a `security_storage` jest `granted`. Sygnały dataLayer są lokalne i nie stanowią same w sobie transmisji do GA4.

**Zdarzenie kluczowe i metoda jego zliczania w GA4:** `generate_lead`, zliczanie raz na zdarzenie (once per event). Dodatkowo logika formularza ogranicza lokalny sukces do jednego na wyświetlenie strony. Nie jest to ograniczenie do jednego sukcesu na użytkownika lub sesję.

**Utworzone wymiary niestandardowe:** `cta_location`, `form_id`, `section_id` – zakres zdarzenia (event-scoped), odpowiadający parametrom przesyłanym przez tagi GA4.

## 4 Testy strony i pomiaru

| Scenariusz | Oczekiwany wynik | Wynik rzeczywisty | Dowód | Poprawka i wynik ponownego testu |
|---|---|---|---|---|
| CTA w różnych miejscach | Oba CTA prowadzą do formularza, parametry `hero` i `oferta` odróżniają kliknięcia. | Potwierdzono poprawne działanie obu CTA i rozróżnienie lokalizacji w testach. | Zapis obserwacji z GTM Preview/DebugView, 01.12.2026. | Ujednolicono tekst CTA na „Zamów darmową wycenę”; identyfikatory zachowano. |
| Krótka i odpowiednio długa widoczność sekcji | Brak zdarzenia przy niespełnieniu progu; `section_view` po 50% widoczności przez min. 2 s. | Potwierdzono brak zdarzenia w krótkiej próbie i wystąpienie w odpowiednio długiej. | Zapis obserwacji z GTM Preview/DebugView, 01.12.2026. | Reguła pozostaje raz na stronę; wartość `section_id` do dodatkowego potwierdzenia w odbiorze. |
| Błędny formularz | Komunikaty błędów, brak zdarzeń sukcesu. | Wpisanie `test`, liczby 0 i pozostawienie pustego wyboru pakietu wywołało trzy błędy. W próbie DebugView pojawił się `form_start`, bez nowego `generate_lead`. | `S3_negatywny_test.png` oraz zapis obserwacji z DebugView. | Walidacja działa; brak osobnego zrzutu DebugView dla tej próby, do uzupełnienia w razie potrzeby. |
| Poprawny formularz | Jeden sukces w GA4 i Meta przy odpowiednich zgodach. | Przy fikcyjnych danych i zgodzie analitycznej zarejestrowano lokalny `lead_success` oraz `generate_lead` z `form_id=lead-form` w GA4 DebugView. Meta jeszcze niewdrożona. | `S2_dataLayer.png`, `S3_generate_lead.png`. | Powtórzono pozytywny test GA4 po usunięciu dodatkowego tagu Google – odbiór potwierdzony. |
| Podwójne kliknięcie | Brak podwójnego sukcesu. | Po sukcesie przycisk jest blokowany do przeładowania. Zrzut dataLayer pokazuje jeden `lead_success` (`length: 1`). | `S2_dataLayer.png`; wcześniejszy raport testów. | Dodatkowy test szybkiego podwójnego kliknięcia można powtórzyć; sam zrzut nie pokazuje liczby kliknięć. |
| Widok mobilny i obsługa klawiaturą | Czytelny układ, dostępne CTA i pola, widoczny fokus. | Widoki komputerowy i mobilny sprawdzono; wcześniejszy raport potwierdza test klawiatury, zrzut walidacji pokazuje fokus pierwszego błędnego pola. | `S2_desktop.png`, `S2_mobile.png`, `S3_negatywny_test.png`. | Usunięto baner, informacje przeniesiono do stopki. Zrzuty wyglądu należy zachować w aktualnej wersji; ponowny test pełnej ścieżki klawiaturą i ustawień prywatności po publikacji. |
| Działanie poza Preview | Opublikowana konfiguracja działa. | 08.12.2026 po publikacji v3 wykonano próbę w zwykłym wejściu incognito, bez Preview. W Realtime pojawiły się `page_view`, `cta_click`, `form_start` i `generate_lead`; w dodatkowej próbie potwierdzono także `section_view`. | `S3_GA4_poza_preview.png`; zapis dodatkowej obserwacji `section_view`. | Opublikowano v3 i zapisano eksport `gtm/GTM-MCNXR86T_v3.json`. Po wdrożeniu Meta i Clarity powtórzyć test. |

### Podpisy dowodów

![Widok komputerowy](dowody/S2_desktop.png)

*Dowód S2_desktop.png: czytelność i rozmieszczenie elementów LP w widoku komputerowym; nie potwierdza działania analityki.*

![Widok mobilny](dowody/S2_mobile.png)

*Dowód S2_mobile.png: rozmieszczenie tekstu i CTA w widoku mobilnym; nie potwierdza poprawności na wszystkich urządzeniach ani pełnej obsługi klawiaturą. Docelowe ustawienia zrzutów: 1366 × 768 px i 390 × 844 px.*

![Lokalny sygnał sukcesu](dowody/S2_dataLayer.png)

*Dowód S2_dataLayer.png: konsola pokazuje jeden lokalny `lead_success`, `form_id=lead-form` i techniczny identyfikator GTM, bez wartości wpisanych do pól. Nie potwierdza transmisji do GA4 ani samodzielnie wyniku testu podwójnego kliknięcia.*

![Odbiór generate_lead](dowody/S3_generate_lead.png)

*Dowód S3_generate_lead.png: odbiór `generate_lead` z parametrem `form_id=lead-form` w GA4 DebugView. Nie jest dowodem rzeczywistego pozyskania klienta ani działania opublikowanej konfiguracji poza Preview.*

![Negatywny test formularza](dowody/S3_negatywny_test.png)

*Dowód S3_negatywny_test.png: komunikaty walidacyjne przy trzech błędnych polach. Sam obraz nie dowodzi braku transmisji do GA4; brak nowego zdarzenia sukcesu potwierdzono osobno w obserwacji DebugView.*

![GA4 poza Preview](dowody/S3_GA4_poza_preview.png)

*Dowód S3_GA4_poza_preview.png (08.12.2026): raport Realtime pokazuje m.in. 2 zdarzenia `page_view` oraz po jednym `cta_click`, `form_start` i `generate_lead`. Po wykonaniu próby bez Preview pojawiły się trzy oczekiwane zdarzenia interakcji. Raport obejmuje ostatnie 30 minut, dlatego nie izoluje całkowicie pojedynczej próby ani nie dowodzi braku podwójnego pomiaru odsłon. `section_view` potwierdzono oddzielnie po zatrzymaniu się przy ofercie; wynik udokumentowano zapisem obserwacji, bez konieczności osobnego zrzutu.*

### Zgody

W tabeli odróżniamy potwierdzone wyniki GA4 od oczekiwanych zachowań niewdrożonych jeszcze narzędzi Meta i Clarity.

| Scenariusz | GA4 | Meta | Clarity | Dowód z GTM i kontroli transmisji |
|---|---|---|---|---|
| Brak wyboru | 15.12.2026 w świeżym oknie incognito, przed wyborem zgody, nie zaobserwowano żądań GA4 `collect`. | Plan: blokada. | Plan: blokada. | Zapis obserwacji Network, filtr `collect`, bez wyboru opcji w Cookiebot. Test dotyczy transmisji GA4; osobny odczyt stanu tagów w tym scenariuszu nie został udokumentowany. |
| Odmowa wszystkich | Potwierdzona blokada tagu CTA; w próbie formularza brak żądań GA4 `collect`. | Plan: blokada. | Plan: blokada. | `S3_odmowa_zgody.png`, `S3_brak_transmisji.png`. |
| Tylko analityka | Potwierdzono odbiór zdarzeń GA4 przy zgodzie analitycznej. | Plan: blokada bez zgody marketingowej. | Plan: uruchomienie przy zgodzie analitycznej. | `S3_generate_lead.png`, zapis obserwacji Preview/DebugView; brak osobnego dowodu pełnej kontroli sieci dla tego scenariusza. |
| Tylko marketing | Oczekiwany brak GA4; osobny test do wykonania. | Plan: uruchomienie. | Plan: blokada bez zgody analitycznej. | Do wykonania po wdrożeniu Meta. |
| Zgoda na obie kategorie | Oczekiwane uruchomienie GA4; osobna próba pełnej zgody do udokumentowania. | Plan: uruchomienie. | Plan: uruchomienie. | Pełny test po wdrożeniu Meta i Clarity. |
| Cofnięcie zgód i przeładowanie | Potwierdzono przeładowanie strony po cofnięciu zgody. Po odmowie tag CTA zablokowany i brak `collect` w próbie. | Plan: blokada po cofnięciu marketingu i przeładowaniu. | Plan: blokada po cofnięciu analityki i przeładowaniu. | Zapis obserwacji przeładowania; `S3_odmowa_zgody.png`, `S3_brak_transmisji.png` dokumentują stan odmowy. |

**Jak można zmienić decyzję i co dzieje się z załadowanymi narzędziami:** Przycisk „Ustawienia prywatności” w stopce ponownie otwiera okno Cookiebot przez `Cookiebot.renew()`. Zmiana decyzji aktualizuje stan zgód; po wycofaniu zgody mechanizm JavaScript przeładowuje stronę, aby załadowane wcześniej narzędzia nie kontynuowały pomiaru bez wymaganej zgody. Zmiana nie usuwa automatycznie wcześniej zebranych danych. Po aktualizacji stopki należy ponownie sprawdzić otwieranie okna na publicznym LP.

![Odmowa zgody w GTM](dowody/S3_odmowa_zgody.png)

*Dowód S3_odmowa_zgody.png: tag GA4 dla CTA zablokowany przez ustawienia zgód w GTM Preview. Samo zablokowanie tagu nie dowodzi braku wszystkich transmisji.*

![Brak transmisji GA4](dowody/S3_brak_transmisji.png)

*Dowód S3_brak_transmisji.png: kontrola Network z filtrem `collect` podczas próby przy odmowie zgody; brak pasujących żądań GA4 (0 wyników w obserwowanym zestawie). Dowód dotyczy tej próby i filtra, nie całego przyszłego ruchu ani Meta i Clarity.*

## 5 Analiza GA4

**Okres, populacja, URL, filtry, typ lejka, przejścia i limit czasu:** 01–14.12.2026 (odczyt 15.12.2026; zakres przyjęty zgodnie z ustawieniami analizy, niewidoczny na zrzutach samych wyników). Populacja: aktywni użytkownicy GA4 w zamkniętym lejku własnego LP. Adres: `https://mklosowska.github.io/zielona-niania/`. Filtr „Lokalizacja strony zawiera `mklosowska.github.io/zielona-niania/`” uwzględnia również wejścia z UTM. Eksploracja „Zielona Niania – lejek konwersji”, metoda Eksploracja ścieżki, wizualizacja standardowa, przełącznik „Otwórz ścieżkę” wyłączony, bez porównania segmentów i podziału według urządzeń. Kroki: `page_view → form_start → generate_lead`, przejścia pośrednie. Nie ustawiano dodatkowego limitu czasu między krokami.

**Jednostka analizy i możliwość obejmowania wielu sesji:** Aktywni użytkownicy GA4, nie pojedyncze zdarzenia ani sesje. Bez dodatkowego limitu lub warunku sesji kroki mogą wystąpić w różnych sesjach. Wynik nie jest współczynnikiem konwersji sesyjnej.

Odczyt 15.12.2026, po przetworzeniu danych z okresu testowego:

| Krok | Użytkownicy | Przejście z poprzedniego kroku |
|---|---:|---:|
| `page_view` | 7 (N1) | — |
| `form_start` | 6 (N2) | 85,71% (6/7) |
| `generate_lead` | 4 (N3) | 66,67% (4/6) |

**Ukończenie całego zamkniętego lejka `N3/N1`:** 4/7 × 100% = 57,14%. Między wyświetleniem strony a rozpoczęciem formularza odnotowano 1 porzucenie (14,29%), a między rozpoczęciem a zakończeniem formularza 2 porzucenia (33,33%). Łącznie 3 z 7 użytkowników nie ukończyło lejka. Najwięcej porzuceń wystąpiło na drugim przejściu, co może wynikać z zaplanowanych prób bez zakończenia formularza; nie jest to dowód problemu z formularzem. Wyniki obejmują cały ruch testowy z wybranego okresu, nie wyłącznie sześć prób UTM.

Dowód: zapis odczytu eksploracji ścieżki GA4 z 15.12.2026. Wstępny odczyt z 08.12.2026 wynosił 1/1/1; zastąpiono go aktualnymi wynikami.

| Lokalizacja CTA | Liczba kliknięć |
|---|---:|
| `hero` | 3 |
| `oferta` | 1 |
| Łącznie | 4 |

Konfiguracja zestawienia: Eksploracja swobodna w tej samej eksploracji, wiersze `cta_location`, wartości „Liczba zdarzeń”, filtry „Nazwa wydarzenia ściśle pasuje do `cta_click`” oraz „Lokalizacja strony zawiera `mklosowska.github.io/zielona-niania/`”; ten sam okres. Odczyt 15.12.2026. Poprzedni odczyt z 08.12.2026 wynosił 2 kliknięcia w hero i 1 w ofercie.

**Co wiemy o kliknięciach, a czego nie możemy stwierdzić bez pomiaru ekspozycji:** Hero odpowiada za 3 z 4 kliknięć (75%), oferta za 1 z 4 (25%). Jest to udział w zarejestrowanych kliknięciach, nie CTR. Nie znamy liczby ekspozycji poszczególnych CTA; `section_view` mierzy widoczność sekcji oferty, a nie osobno obu przycisków. Nie można stwierdzić, że hero jest skuteczniejsze. Formularz można też osiągnąć bez kliknięcia mierzonego CTA.

**Linki UTM i sposób przeprowadzenia prób:** Przygotowano i sprawdzono dwa adresy do tego samego LP:

- Newsletter: https://mklosowska.github.io/zielona-niania/?utm_source=newsletter&utm_medium=email&utm_campaign=projekt1
- Facebook: https://mklosowska.github.io/zielona-niania/?utm_source=facebook&utm_medium=paid_social&utm_campaign=projekt1

Są to symulowane źródła wejść, nie dowód emisji reklamy. UTM nie umieszczano w wewnętrznych CTA. Próby zaplanowano poza Preview, w oddzielnych świeżych oknach incognito, przy fikcyjnych danych formularza.

| Próba | Planowany link | Zgoda analityczna | Scenariusz | Wynik zgłoszony przez zespół |
|---|---|---|---|---|
| 1 | Newsletter | Tak | Poprawny formularz | Pozytywny |
| 2 | Facebook | Tak | Poprawny formularz | Pozytywny |
| 3 | Newsletter | Tak | Rozpoczęcie bez zakończenia | Pozytywny |
| 4 | Facebook | Tak | Rozpoczęcie bez zakończenia | Pozytywny |
| 5 | Newsletter | Tak | Wejście bez rozpoczęcia formularza | Pozytywny |
| 6 | Facebook | Nie | Odmowa wszystkich zgód | Pozytywny według relacji; brak osobnego dowodu sieciowego dla tej próby |

W dniu 08.12.2026 przeprowadzono sześć prób testowych z udziałem różnych koleżanek i kolegów z zajęć. Wszystkie próby zakończyły się zgodnie z oczekiwaniami (według potwierdzenia zespołu). Po przetworzeniu danych, 15.12.2026, dokonano ponownego odczytu wyników lejka oraz zestawienia kliknięć CTA w GA4. Dokładne godziny poszczególnych prób nie są znane; tabela przedstawia zaplanowany podział linków UTM i zgłoszone wyniki scenariuszy.

**Kontrolny odczyt Realtime po próbach (08.12.2026):** 7 aktywnych użytkowników w ostatnich 30 minutach i 5 w ostatnich 5 minutach. Karta zdarzeń pokazała `page_view` – 10, `session_start` – 6, `first_visit` – 5, `form_start` – 5, `scroll` – 5, `generate_lead` – 3, `user_engagement` – 3, `cta_click` – 1. Odczyt obejmuje również wcześniejsze wejścia kontrolne i nie pozwala przypisać zdarzeń do każdej próby. Nowe sukcesy są widoczne w Realtime; brak `section_view` w tym odczycie sprawdzono dodatkową próbą, w której zdarzenie pojawiło się. Ponowny odczyt lejka tego samego dnia nadal pokazywał 1/1/1. Aktualny odczyt z 15.12.2026 przedstawiono powyżej.

**Różnica między liczbą prób testowych, sesji, użytkowników i zdarzeń:** Jedna osoba może wykonać kilka prób w jednej lub wielu sesjach, a jedna próba może wygenerować wiele zdarzeń. Użytkownik GA4 jest identyfikowany przez mechanizmy analityczne, nie musi odpowiadać jednej osobie fizycznej. Próby bez zgody analitycznej nie powinny trafiać do GA4 w przyjętym wariancie pomiaru. Sześć prób nie oznacza sześciu sesji ani sześciu użytkowników; liczb zdarzeń z Realtime nie podstawiamy do lejka użytkowników.

## 6 Meta i remarketing

**Dowód odbioru PageView i Lead we właściwym źródle danych:** 08.12.2026 utworzono Zielona Niania – Meta Pixel (ID `1671263464776708`). W GTM zapisano tag `Meta – Pixel – PageView` typu niestandardowy HTML, bez fragmentu noscript, z regułą `CE – consent update`, uruchamianiem raz na stronę oraz wymaganymi zgodami `ad_storage`, `ad_user_data` i `ad_personalization`. Tag nie został jeszcze przetestowany ani opublikowany. Do wykonania: tag `Lead` na `lead_success`, wyłączenie automatycznego zaawansowanego dopasowania i potwierdzenie odbioru obu zdarzeń w Test Events. Nie przekazujemy treści pól formularza.

| Element grupy | Konfiguracja |
|---|---|
| Źródło danych | Zielona Niania – Meta Pixel, ID `1671263464776708`; do wykorzystania przy konfiguracji grupy. |
| Warunek włączenia i zakres LP | Plan: odwiedzający LP, `PageView` z adresem odpowiadającym własnej stronie. |
| Okres włączenia | Do ustalenia w konfiguracji grupy. |
| Wykluczenie i jego zakres | Plan: osoby, które wywołały `Lead` na własnym LP. |
| Okres wykluczenia | Do ustalenia w konfiguracji grupy. |
| Nazwa grupy lub grup | Propozycja: Zielona Niania – odwiedzający LP bez Lead. |
| Status konfiguracji i dowód | Niewykonane – spotkanie 4; dołączyć dowód rzeczywistych reguł grupy. |

**Proponowany komunikat remarketingowy i uzasadnienie wyboru:** „Wyjeżdżasz? Zgłoś zainteresowanie bezpłatną wyceną opieki nad roślinami”. Komunikat przypomina o potrzebie wynikającej z briefu i zachęca do powrotu do formularza, bez obietnicy rzeczywistej rezerwacji. Jest projektem komunikatu, nie uruchomioną reklamą.

## 7 Clarity i obserwacja UX

**Dowód instalacji, właściwego stanu zgód i maskowania:** Do wykonania na spotkaniu 4. Plan: uruchomić Clarity przez GTM dopiero po zgodzie analitycznej, sprawdzić instalację, maskowanie danych formularza i blokadę bez odpowiedniej zgody.

**Źródło obserwacji:** Do wyboru po wykonaniu zadania – własny LP lub oficjalne demo. Preferowany własny LP, jeśli dostępne będą nagrania.

**Czas próby, urządzenie i liczba obserwowanych sesji:** Do uzupełnienia na podstawie rzeczywistej obserwacji.

**Obserwacja:** Brak wyników Clarity na obecnym etapie.

**Hipoteza i alternatywne wyjaśnienie:** Do sformułowania po obejrzeniu sesji; nie przypisujemy użytkownikom motywacji bez dowodu.

**Proponowana poprawka oraz sposób jej sprawdzenia:** Do opracowania na podstawie obserwacji UX w Clarity. Przykładowy kierunek: jeżeli testerzy nie dostrzegają CTA, sprawdzić jego widoczność i powtórzyć próbę po zmianie; nie jest to wynik obserwacji.

## 8 Wnioski i kompletność

| Obserwacja oparta na dowodzie | Hipoteza | Alternatywa | Następne sprawdzenie i miara |
|---|---|---|---|
| Przy błędnych danych widoczne są trzy komunikaty walidacyjne (`S3_negatywny_test.png`). | Komunikaty przy polach ułatwiają poprawienie błędów. | Użytkownik może nadal nie rozumieć wymaganego formatu lub wyboru pakietu. | Próby z innymi testerami; odsetek poprawionych formularzy i liczba ponownych błędów. |
| Po poprawnej walidacji w dataLayer wystąpił jeden `lead_success`; w GA4 odebrano `generate_lead` (`S2_dataLayer.png`, `S3_generate_lead.png`). | Mapowanie zdarzenia i blokada ponownej wysyłki ograniczają sztuczne zawyżanie sukcesów. | Kolejne wyświetlenia strony mogą generować dodatkowe sukcesy tej samej osoby. | Test podwójnego kliknięcia i ponownych wyświetleń; porównanie liczby lokalnych sukcesów z odbiorem GA4. |
| Przy odmowie zgody zablokowano tag CTA i nie zaobserwowano żądań `collect` (`S3_odmowa_zgody.png`, `S3_brak_transmisji.png`). | Dodatkowy warunek zgody skutecznie ogranicza transmisję GA4 w badanej próbie. | Inne scenariusze lub tagi mogą zachowywać się inaczej. | Powtórzyć macierz zgód dla wszystkich narzędzi; kontrola tagów i żądań sieciowych. |
| Zestawienie CTA z 15.12.2026: hero – 3 kliknięcia, oferta – 1 (zapis odczytu GA4). | CTA w hero może być częściej zauważane, ponieważ znajduje się wyżej. | Testerzy mogli częściej widzieć hero lub korzystać z niego zgodnie ze scenariuszem próby. | Zmierzyć ekspozycję obu CTA i porównać liczbę kliknięć względem ekspozycji przy większej liczbie prób. |
| Lejek GA4 z 15.12.2026: 7/6/4; dwa porzucenia po rozpoczęciu formularza. | Część porzuceń może wynikać z celowych prób bez wysłania. | Nie można wykluczyć trudności w wypełnianiu formularza. | Przeprowadzić próby z jednolitym celem i obserwować błędy oraz odsetek ukończeń. |
| Przed pierwszym wyborem zgody nie zaobserwowano żądań `collect` (15.12.2026, Network). | Domyślny stan zgód ogranicza transmisję GA4. | Wynik dotyczy pojedynczej próby i zastosowanego filtra. | Powtórzyć kontrolę po wdrożeniu Meta i Clarity dla wszystkich kategorii zgody. |

**Podział pracy i wkład każdej osoby:**

- Monika Kłosowska – do uzupełnienia
- Marta Kreis – do uzupełnienia
