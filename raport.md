# Raport projektu LP z AI i analityką

## Informacje o projekcie

| Pole | Odpowiedź |
|---|---|
| Nazwa projektu | Zielona Niania – hotel i opieka nad roślinami |
| Autorzy | Monika Kłosowska, Marta Kreis |
| Publiczny adres LP | https://mklosowska.github.io/zielona-niania/ |
| Data i zakres testów | 24.11.2026 – testy funkcjonalne LP; 01.12.2026 – testy dataLayer, GTM, GA4, zgód i walidacji oraz aktualizacja wyglądu LP. |
| Numer finalnej wersji GTM | Do uzupełnienia po publikacji finalnej konfiguracji. Obecnie opublikowana wersja 2 „P1 – Cookiebot CMP i Consent Mode”; kontener `GTM-MCNXR86T`. Konfiguracja GA4 sprawdzona w Preview. |
| Usługa GA4 i strumień | Zielona Niania – GA4; Zielona Niania – Web; identyfikator pomiaru `G-J7C554WSJV`. |
| Źródło danych Meta | Do uzupełnienia |
| Projekt Clarity | Do uzupełnienia |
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

Konfiguracja GA4 poniżej została przygotowana i przetestowana w GTM Preview. Meta pozostaje planem wdrożenia na spotkanie 4.

| Zachowanie | Sygnał źródłowy lub reguła GTM | GA4 | Meta | Parametry i częstotliwość |
|---|---|---|---|---|
| Wyświetlenie LP | `CE – consent update` (`cookie_consent_update`), tag `GA4 – Google tag` | `page_view` | `PageView` (plan) | Standardowe parametry GA4, m.in. `page_location`; inicjalizacja tagu Google raz na wyświetlenie strony po zgodzie analitycznej. |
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
| Działanie poza Preview | Opublikowana konfiguracja działa. | Publiczny LP działał podczas testów; finalna konfiguracja GA4 nie została jeszcze opublikowana. | Adres LP; test GA4 poza Preview do wykonania. | Opublikować finalną wersję GTM, sprawdzić GA4 Realtime bez Preview i wyeksportować opublikowany kontener. |

### Dowody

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

### Zgody

W tabeli odróżniamy potwierdzone wyniki GA4 od oczekiwanych zachowań niewdrożonych jeszcze narzędzi Meta i Clarity.

| Scenariusz | GA4 | Meta | Clarity | Dowód z GTM i kontroli transmisji |
|---|---|---|---|---|
| Brak wyboru | Oczekiwany brak uruchomienia tagów przy domyślnym `denied`; pełny osobny test do wykonania. | Plan: blokada. | Plan: blokada. | Ustawienia domyślne CMP; świeża sesja bez decyzji i kontrola Network do potwierdzenia. |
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

**Okres, populacja, URL, filtry, typ lejka, przejścia i limit czasu:** Do wykonania w Eksploracjach GA4. Plan: wybrać rzeczywisty okres prób testowych i użytkowników własnego LP (`https://mklosowska.github.io/zielona-niania/`), uwzględniając wejścia z parametrami UTM. Lejek zamknięty, kolejność `page_view → form_start → generate_lead`, przejścia pośrednie (dopuszczalne zdarzenia pomiędzy krokami). Okres, dokładny filtr i limit czasu należy zapisać zgodnie z faktyczną konfiguracją eksploracji.

**Jednostka analizy i możliwość obejmowania wielu sesji:** Użytkownik GA4, nie pojedyncza próba ani sesja. Bez dodatkowego ograniczenia lejek może obejmować kroki wykonane w różnych sesjach. Konfigurację i wynik należy udokumentować po utworzeniu eksploracji.

| Krok | Użytkownicy | Przejście z poprzedniego kroku |
|---|---:|---:|
| `page_view` | Do uzupełnienia (N1) | — |
| `form_start` | Do uzupełnienia (N2) | N2/N1 × 100% |
| `generate_lead` | Do uzupełnienia (N3) | N3/N2 × 100% |

**Ukończenie całego zamkniętego lejka `N3/N1`:** Do obliczenia jako N3/N1 × 100%, jeśli N1 jest większe od zera. Brak wyniku przed wykonaniem eksploracji.

| Lokalizacja CTA | Liczba kliknięć |
|---|---:|
| `hero` | Do uzupełnienia |
| `oferta` | Do uzupełnienia |

Plan zestawienia: eksploracja swobodna, wiersze `cta_location`, miara liczba zdarzeń, filtr `event_name=cta_click`, okres i zakres LP zgodne z analizą lejka.

**Co wiemy o kliknięciach, a czego nie możemy stwierdzić bez pomiaru ekspozycji:** Liczba kliknięć określa, z którego CTA częściej korzystano w badanej populacji. Nie można z niej wyznaczyć współczynnika kliknięć ani stwierdzić, że jedno CTA jest skuteczniejsze, bez informacji o liczbie ekspozycji każdego przycisku. `section_view` mierzy widoczność oferty, a nie osobno obu CTA ani przeczytanie tekstu.

**Linki UTM i sposób przeprowadzenia prób:** Do przygotowania i wykorzystania w co najmniej sześciu próbach z innymi parami. Proponowane linki (jeszcze nieprzetestowane):

- https://mklosowska.github.io/zielona-niania/?utm_source=instagram&utm_medium=social&utm_campaign=projekt_lp
- https://mklosowska.github.io/zielona-niania/?utm_source=facebook&utm_medium=social&utm_campaign=projekt_lp

Zapisać faktyczne daty, wykorzystane linki, scenariusze i wyniki prób. Nie traktować powyższych linków jako dowodu przeprowadzenia kampanii.

**Różnica między liczbą prób testowych, sesji, użytkowników i zdarzeń:** Jedna osoba może wykonać kilka prób w jednej lub wielu sesjach, a jedna próba może wygenerować wiele zdarzeń. Użytkownik GA4 jest identyfikowany przez mechanizmy analityczne, nie musi odpowiadać jednej osobie fizycznej. Próby bez zgody analitycznej nie powinny trafiać do GA4 w przyjętym wariancie pomiaru. Liczby prób, sesji, użytkowników i zdarzeń nie są równoważne.

## 6 Meta i remarketing

**Dowód odbioru PageView i Lead we właściwym źródle danych:** Do uzupełnienia po wdrożeniu rzeczywistego Meta Pixela i sprawdzeniu zdarzeń w narzędziu Test Events. Plan: `PageView` po zgodzie marketingowej, `Lead` po `lead_success` przy odpowiedniej zgodzie; bez przesyłania treści formularza.

| Element grupy | Konfiguracja |
|---|---|
| Źródło danych | Do uzupełnienia – rzeczywisty Pixel zespołu. |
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

**Ograniczenia ruchu testowego i interpretacji:** Dane dotyczą demonstracji, nie rzeczywistej sprzedaży. Niewielka liczba prób i różne decyzje o zgodach ograniczają reprezentatywność. Nie można wyciągać wniosków o skuteczności marketingu, preferencjach całej populacji ani rzeczywistej konwersji biznesowej. DebugView potwierdza odbiór konkretnych zdarzeń, ale nie zastępuje analizy lejka i testu produkcyjnego.

**Elementy niedostępne lub niedokończone oraz ich przyczyna:** Publikacja finalnej wersji GTM, kontrola poza Preview i eksport JSON; eksploracje GA4, linki UTM i sześć prób; pełna macierz zgód; Meta Pixel i remarketing; Clarity i obserwacja UX – kolejne etapy projektu. Do potwierdzenia aktualne zrzuty wyglądu po usunięciu banera, działanie przycisku prywatności po publikacji, szczegółowe obserwacje drugiej pary i podział ról. Brak liczb w analizie wynika z niewykonanych jeszcze eksploracji, a nie z zerowych wyników.

**Podział pracy i wkład każdej osoby:**

- Monika Kłosowska – do uzupełnienia
- Marta Kreis – do uzupełnienia

### Lista plików

- [x] Raport zawiera działający adres LP (używany w dotychczasowych testach).
- [ ] Dołączono pliki strony i zasoby do finalnej paczki `strona/`.
- [ ] Dołączono eksport właściwej, opublikowanej wersji GTM.
- [ ] Dowody mają podpisy i odpowiadają opisanym scenariuszom (podpisy dotychczasowych ośmiu zrzutów przygotowano; pozostają dowody kolejnych etapów i kontrola aktualnych nazw plików).
- [x] Dane demonstracyjne są wyraźnie oznaczone; brak obserwacji z cudzego demo na tym etapie.
- [ ] W paczce nie ma haseł ani danych dostępowych – sprawdzić przed oddaniem.
