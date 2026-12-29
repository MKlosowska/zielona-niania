# Raport projektu LP z AI i analityką

## Informacje o projekcie

| Pole | Odpowiedź |
|---|---|
| Nazwa projektu | Zielona Niania – hotel i opieka nad roślinami |
| Autorzy | Monika Kłosowska, Marta Kreis |
| Publiczny adres LP | https://mklosowska.github.io/zielona-niania/ |
| Data i zakres testów | 24.11.2026 – testy strony; 01.12.2026 – formularz, GTM, GA4 i zgody; 08.12.2026 – GA4, UTM i publikacja v3; 15.12.2026 – analiza danych GA4; 29.12.2026 – Meta, remarketing, Clarity, testy zgód i publikacja v4. |
| Numer finalnej wersji GTM | Wersja 4 (29.12.2026), kontener `GTM-MCNXR86T`, eksport: `gtm/GTM-MCNXR86T_v4.json`. |
| Usługa GA4 i strumień | Zielona Niania – GA4; Zielona Niania – Web; ID `G-J7C554WSJV`. |
| Źródło danych Meta | Zielona Niania – Meta Pixel, ID `1671263464776708`. |
| Projekt Clarity | Zielona Niania – Clarity, ID `100tjvp1c6z`. |
| Użyty CMP | Cookiebot z Google Consent Mode. |
| Użyte narzędzia AI | ChatGPT – pomoc przy tworzeniu kodu, konfiguracji analityki i rozwiązywaniu problemów. |

## 1 Brief i struktura LP

**Brief:** Zielona Niania to fikcyjna usługa opieki nad roślinami podczas wyjazdu właściciela. Strona jest skierowana do osób, które nie mają komu zostawić swoich roślin. Oferuje darmową wycenę opieki oraz możliwość skorzystania z Roślinnego SPA. Potencjalne źródła wejść to Facebook, Instagram i grupy miłośników roślin. Główną obawą klienta jest bezpieczeństwo roślin, dlatego opisano przegląd zdrowia, kwarantannę i indywidualną pielęgnację. Oba CTA prowadzą do tego samego formularza.

Celem strony jest demonstracyjne zgłoszenie zainteresowania usługą. Sukces następuje po podaniu poprawnego fikcyjnego e-maila, liczby roślin od 1 do 200 i wyborze pakietu. Po poprawnym wypełnieniu formularza pojawia się komunikat sukcesu i rejestrowane jest zdarzenie lead_success. Formularz nie wysyła danych na serwer.

**Makieta i uzasadnienie kolejności sekcji:** Sekcja Hero przedstawia usługę i zachęca do skorzystania z darmowej wyceny. Następnie prezentowana jest oferta, korzyści oraz sposób działania hotelu dla roślin. Na końcu znajduje się formularz. Taka kolejność pozwala użytkownikowi najpierw zapoznać się z ofertą, a następnie zgłosić zainteresowanie usługą.

![Makieta LP](dowody/S1_makieta.png)

**Źródła grafik i innych materiałów:** Grafika rośliny oraz treści strony zostały przygotowane z pomocą AI. Inspiracja tematyczna: [Schronisko dla Roślin – hotel dla roślin](https://schroniskodlaroslin.com/wydarzenia/hotel-dla-roslin/).

## 2 Decyzje dotyczące pracy z AI

| Obszar | Polecenie lub jego fragment | Propozycja AI | Decyzja i uzasadnienie | Sposób sprawdzenia |
|---|---|---|---|---|
| Struktura i treść | Przygotuj nagłówek i opis oferty. | Rozbudowane hasło i gwarancja bezpieczeństwa. | Wybrano prostsze hasło o wyjeździe na urlop i opis faktycznych elementów fikcyjnej oferty. | Porównanie z briefem i widokiem strony. |
| Budowa i UX | Przygotuj formularz z walidacją bez rzeczywistej wysyłki. | Standardowy formularz HTML. | Użyto własnej walidacji JS, `preventDefault()`, komunikatów błędów i blokady ponownej wysyłki. | Test poprawnych i błędnych danych. |
| Pomiar | Jak uruchamiać GA4 tylko po zgodzie i uniknąć dublowania zdarzeń? | Cookiebot, osobne tagi GA4 i reguły zgód. | Zastosowano podstawowy Consent Mode i wyłączono dodatkowy pomiar formularza oraz zbędny tag Google. | GTM Preview, DebugView i Network. |

**Przykład poprawionej propozycji AI:** Początkowo informacja o charakterze demonstracyjnym projektu znajdowała się w żółtym banerze na górze strony. Baner za bardzo przyciągał uwagę, dlatego zdecydowałyśmy się przenieść tę informację do stopki.

## 3 Słownik zdarzeń

| Zachowanie | Sygnał źródłowy lub reguła GTM | GA4 | Meta | Parametry i częstotliwość |
|---|---|---|---|---|
| Wyświetlenie LP | `CE – consent update` (`cookie_consent_update`) | `page_view` | `PageView` | Raz na stronę po odpowiedniej zgodzie; standardowe parametry odsłony. |
| Kliknięcie CTA | `cta_click` / `CE – cta_click` | `cta_click` | — | `cta_location=hero` lub `oferta`, każde kliknięcie. |
| Widoczność oferty | `EV – section_view` | `section_view` | — | `section_id=oferta`; 50% sekcji przez 2 s, raz na stronę. |
| Rozpoczęcie formularza | `form_start` / `CE – form_start` | `form_start` | — | `form_id=lead-form`, pierwsza zmiana pola, raz na stronę. |
| Poprawny formularz | `lead_success` / `CE – lead_success` | `generate_lead` | `Lead` | Raz na stronę po walidacji; w GA4 `form_id=lead-form`. |

**Zdarzenie kluczowe i metoda zliczania w GA4:** `generate_lead`, raz na zdarzenie. Logika formularza pozwala na jeden sukces na wyświetlenie strony.

**Wymiary niestandardowe:** `cta_location`, `form_id`, `section_id` (zakres zdarzenia).

## 4 Testy strony i pomiaru

| Scenariusz | Oczekiwany wynik | Wynik rzeczywisty | Dowód | Poprawka i ponowny test |
|---|---|---|---|---|
| CTA w różnych miejscach | Przejście do formularza i rozróżnienie CTA. | Oba CTA działają. | GTM Preview i DebugView, 01.12.2026. | Ujednolicono tekst CTA. |
| Widoczność oferty | Zdarzenie po 50% widoczności przez 2 s. | Zdarzenie pojawiło się po spełnieniu warunku. | Obserwacja w GTM/GA4. | Ustawiono raz na stronę. |
| Błędny formularz | Błędy, brak sukcesu. | Komunikaty dla błędnego e-maila, liczby 0 i braku pakietu; brak nowego `generate_lead` w próbie GA4. | S3_negatywny_test.png. | Własna walidacja JS. |
| Poprawny formularz | Jeden sukces w GA4 i Meta. | `generate_lead` odebrany w GA4, `Lead` wysłany do Meta. | S3_generate_lead.png, S4_Meta_zdarzenia.png, S4_Meta_transmisja.png. | Oba tagi Meta przetestowano 29.12.2026. |
| Podwójne kliknięcie | Brak powtórnego sukcesu. | Przycisk po sukcesie jest zablokowany; dataLayer zawiera jeden `lead_success` w badanej próbie. | S2_dataLayer.png. | Blokada ponownej wysyłki do odświeżenia strony. |
| Mobile i klawiatura | Czytelna strona i dostępny formularz. | Sprawdzono widok komputerowy, mobilny i fokus pól. | S2_desktop.png, S2_mobile.png, S3_negatywny_test.png. | Usunięto baner, informacje przeniesiono do stopki. |
| Poza Preview | Pomiar działa na publicznej stronie. | GA4 Realtime sprawdzono 08.12.2026; 29.12.2026 potwierdzono transmisje GA4, Meta Lead i Clarity bez Preview. | S3_GA4_poza_preview.png, S4_Test_poza_preview.png. | Opublikowano v4. |

![Widok komputerowy](dowody/S2_desktop.png)

![Widok mobilny](dowody/S2_mobile.png)

*Zrzuty pokazują układ strony na komputerze i telefonie.*

![Sygnał w dataLayer](dowody/S2_dataLayer.png)

*Jeden lokalny `lead_success` bez treści pól.*

![Wynik GA4](dowody/S3_generate_lead.png)

*GA4 DebugView odebrał `generate_lead` z parametrem `form_id=lead-form`.*

![Błędny formularz](dowody/S3_negatywny_test.png)

*Zrzut pokazuje błędy walidacji. Brak sukcesu sprawdzono dodatkowo w DebugView.*

![GA4 poza Preview](dowody/S3_GA4_poza_preview.png)

*Zdarzenia w Realtime po publikacji v3; wyniki obejmują ruch z ostatnich 30 minut.*

### Zgody

29.12.2026 sprawdzono wszystkie scenariusze za pomocą Cookiebot, GTM Preview i Network (filtr `/collect|facebook|clarity/`).

| Scenariusz | GA4 | Meta | Clarity | Dowód |
|---|---|---|---|---|
| Brak wyboru | Blokada | Blokada | Blokada | S4_Zgody_brak_wyboru.png / zapis obserwacji. |
| Odmowa wszystkich | Blokada | Blokada | Blokada | S4_Zgody_odmowa.png / zapis obserwacji. |
| Tylko analityka | Działa | Blokada | Działa | S4_Zgody_tylko_analityka.png. |
| Tylko marketing | Blokada | Działa | Blokada | S4_Zgody_tylko_marketing.png. |
| Pełna zgoda | Działa | Działa | Działa | S4_Zgody_pelna.png. |
| Cofnięcie zgód | Blokada | Blokada | Blokada | Ponowne załadowanie strony i pusta lista pasujących żądań (próba odmowy). |

**Zmiana decyzji:** Przycisk „Ustawienia prywatności” w stopce otwiera ponownie Cookiebot. Po cofnięciu zgody strona jest przeładowywana, żeby wcześniej uruchomione narzędzia nie kontynuowały pomiaru. Nie usuwa to już zebranych danych.

![Blokada GA4 w GTM](dowody/S3_odmowa_zgody.png)

![Brak transmisji GA4](dowody/S3_brak_transmisji.png)

*Wcześniejszy test blokady GA4 w GTM i Network.*

![Pełna zgoda](dowody/S4_Zgody_pelna.png)

*Żądania GA4, Meta i Clarity przy pełnej zgodzie.*

![Odmowa zgody](dowody/S4_Zgody_odmowa.png)

*Brak pasujących żądań po cofnięciu zgód i przeładowaniu strony.*

![Tylko analityka](dowody/S4_Zgody_tylko_analityka.png)

*Widoczne żądania GA4 i Clarity, brak Meta.*

![Tylko marketing](dowody/S4_Zgody_tylko_marketing.png)

*Widoczne żądania Meta (PageView i Lead), brak GA4 i Clarity.*

![Przed wyborem zgody](dowody/S4_Zgody_brak_wyboru.png)

*Brak pasujących żądań przed pierwszą decyzją w Cookiebot.*

![Test końcowy poza Preview](dowody/S4_Test_poza_preview.png)

**Jak można zmienić decyzję i co dzieje się z załadowanymi narzędziami:** Zgodę można zmienić w ustawieniach prywatności w stopce. Po cofnięciu zgody i ponownym załadowaniu strony odpowiednie narzędzia nie uruchamiają się. Wcześniej zebrane dane nie są usuwane.

## 5 Analiza GA4

**Okres i konfiguracja:** 01–14.12.2026, odczyt 15.12.2026. Zamknięty lejek aktywnych użytkowników GA4, filtr adresu zawierającego `mklosowska.github.io/zielona-niania/`. Kroki pośrednie, bez dodatkowego limitu czasu: `page_view → form_start → generate_lead`. Kroki mogą wystąpić w różnych sesjach.

| Krok | Użytkownicy | Przejście z poprzedniego kroku |
|---|---:|---:|
| `page_view` | 7 | — |
| `form_start` | 6 | 85,71% |
| `generate_lead` | 4 | 66,67% |

**Ukończenie lejka:** 4/7 × 100% = **57,14%**. Jedna osoba nie rozpoczęła formularza, a dwie rozpoczęły go, ale nie zakończyły. Część porzuceń mogła wynikać z zaplanowanych scenariuszy testowych.

| Lokalizacja CTA | Liczba kliknięć |
|---|---:|
| Hero | 3 |
| Oferta | 1 |

**Co wiemy o kliknięciach:** Hero odpowiada za 75% kliknięć, ale bez liczby wyświetleń obu przycisków nie można stwierdzić, że jest skuteczniejsze. W eksploracji swobodnej użyto wymiaru `cta_location`, liczby zdarzeń oraz filtrów `cta_click` i adresu LP.

**Linki UTM i sposób przeprowadzenia prób:**

- Newsletter: https://mklosowska.github.io/zielona-niania/?utm_source=newsletter&utm_medium=email&utm_campaign=projekt1
- Facebook: https://mklosowska.github.io/zielona-niania/?utm_source=facebook&utm_medium=paid_social&utm_campaign=projekt1

08.12.2026 przeprowadzono sześć prób z udziałem różnych koleżanek i kolegów. Wszystkie przebiegły zgodnie z oczekiwaniami według zgłoszonych wyników. Linki symulowały źródła wejść; nie prowadzono płatnej kampanii.

| Próba | Planowany link | Zgoda analityczna | Scenariusz |
|---|---|---|---|
| 1 | Newsletter | Tak | Poprawny formularz |
| 2 | Facebook | Tak | Poprawny formularz |
| 3 | Newsletter | Tak | Rozpoczęcie bez zakończenia |
| 4 | Facebook | Tak | Rozpoczęcie bez zakończenia |
| 5 | Newsletter | Tak | Bez rozpoczęcia formularza |
| 6 | Facebook | Nie | Odmowa zgód |

**Różnica między próbami, sesjami, użytkownikami i zdarzeniami:** Jeden użytkownik może wykonać kilka prób, a jedna próba może generować wiele zdarzeń. Ruch bez zgody analitycznej nie powinien być mierzony. Wyniki lejka dotyczą całego okresu 01–14.12, a nie tylko sześciu prób. Kontrolny odczyt Realtime 08.12 pokazał 7 aktywnych użytkowników w ostatnich 30 minutach, 10 odsłon, 5 rozpoczęć i 3 sukcesy formularza; nie są to jednostki zamkniętego lejka.

## 6 Meta i remarketing

**Dowód odbioru PageView i Lead:** Pixel wdrożono przez GTM. PageView uruchamia się po zgodzie marketingowej, Lead po poprawnym zakończeniu formularza. Wyłączono automatyczną konfigurację Pixela (`autoConfig=false`), ponieważ w pierwszym teście pojawiały się dodatkowe zdarzenia. W ponownym teście oba wymagane zdarzenia zostały odebrane.

![Odbiór zdarzeń Meta](dowody/S4_Meta_zdarzenia.png)

*W Menedżerze zdarzeń widoczne są przetworzone PageView i „Kontakt”.*

![Transmisja Meta](dowody/S4_Meta_transmisja.png)

*Network potwierdza techniczne nazwy `ev=PageView` i `ev=Lead`, oba ze statusem 200. Lead oznacza sukces demonstracyjny, nie pozyskanie klienta.*

| Element grupy | Konfiguracja |
|---|---|
| Źródło danych | Zielona Niania – Meta Pixel |
| Warunek włączenia i zakres LP | Osoby odwiedzające URL zawierający `mklosowska.github.io/zielona-niania/`. |
| Okres włączenia | 30 dni |
| Wykluczenie i zakres | Osoby, które wywołały zdarzenie Lead w tym Pixelu. |
| Okres wykluczenia | 30 dni |
| Nazwa grupy | Zielona Niania – odwiedzający LP bez Lead – 30 dni |
| Status | Utworzono 29.12.2026; szacowana wielkość poniżej 1000. |

![Grupa remarketingowa](dowody/S4_Meta_remarketing.png)

*Zrzut pokazuje utworzoną grupę i reguły włączenia oraz wykluczenia.*

**Proponowany komunikat remarketingowy i uzasadnienie wyboru:**

„Planujesz wyjazd? Zadbaj o swoje rośliny i zamów darmową wycenę opieki!”. Komunikat ma zachęcić osoby, które odwiedziły stronę, ale nie wysłały formularza, do powrotu i skorzystania z oferty.

## 7 Clarity i obserwacja UX

**Dowód instalacji, stanu zgód i maskowania:** Microsoft Clarity wdrożono przez GTM (tag `Clarity – Tracking`, raz na stronę, po zgodzie analitycznej). Wyłączono domyślne cookies w ustawieniach Clarity. Ustawiono tryb Balanced i dodatkowe maskowanie elementu `#lead-form`. W Network potwierdzono transmisję przy pełnej zgodzie oraz tylko przy analityce, a także blokadę bez zgody analitycznej. 29.12.2026 w Clarity pojawiły się pierwsze sesje, w tym wejście bez Preview.

![Maskowanie Clarity](dowody/S4_Clarity_maskowanie.png)

*Zrzut potwierdza ustawienia maskowania. Transmisję potwierdzają również S4_Zgody_tylko_analityka.png i S4_Test_poza_preview.png.*

**Źródło obserwacji UX:** —

**Czas próby, urządzenie i liczba obserwowanych sesji:** —

**Obserwacja:** —

**Hipoteza i alternatywne wyjaśnienie:** —

**Proponowana poprawka oraz sposób jej sprawdzenia:** —

## 8 Wnioski i kompletność

| Obserwacja oparta na dowodzie | Hipoteza | Alternatywa | Następne sprawdzenie i miara |
|---|---|---|---|
| 2 porzucenia po rozpoczęciu formularza (lejek 7/6/4). | Formularz może sprawiać trudność. | Testy celowo nie kończyły się sukcesem. | Więcej prób z tym samym celem; odsetek ukończeń. |
| CTA hero – 3 kliknięcia, oferta – 1. | CTA w hero jest bardziej widoczne. | Testerzy mogli nie dotrzeć do oferty. | Pomiar ekspozycji obu przycisków i kliknięć. |
| W testach odmowy nie było pasujących żądań. | Reguły zgód blokują pomiar zgodnie z założeniem. | Wyniki dotyczą konkretnych prób. | Ponowne testy po zmianach w GTM. |

**Ograniczenia:** Dane pochodzą z małej liczby prób i nie są wynikami sprzedaży. Nie można na ich podstawie ocenić skuteczności rzeczywistej kampanii. Nie zapisano dokładnych godzin wszystkich sześciu prób UTM.

**Podział pracy i wkład każdej osoby:**

**Monika Kłosowska:**

- Opracowanie briefu, makiety i treści oraz zbudowanie landing page.
- Testy strony, walidacja formularza, dostosowanie widoku mobilnego i publikacja na GitHub Pages.
- Konfiguracja GTM, Cookiebot, GA4, zdarzeń, lejka i linków UTM.
- Organizacja prób testowych i analiza wyników GA4.
- Wdrożenie i testy Meta Pixel, utworzenie grupy remarketingowej.
- Wdrożenie Clarity, ustawienie maskowania i testy zgód.
- Publikacja finalnej wersji GTM (v4), eksport JSON i test poza Preview.
- Zebranie dowodów i przygotowanie raportu.

**Marta Kreis – do zrobienia:**

- Punkt 7 - dokończenie analizy UX
- Uzupełnienie wniosków i raportu po zrobieniu punktu 7.

**Elementy niedostępne lub niedokończone:** Do wykonania pozostała obserwacja UX w Microsoft Clarity oraz uzupełnienie końcowych wniosków.

### Lista plików

- [x] Raport zawiera działający adres LP.
- [ ] Dołączono pliki strony i zasoby.
- [x] Wyeksportowano finalną wersję GTM v4.
- [ ] Sprawdzono kompletność dowodów i nazw plików.
- [ ] Oznaczono źródło obserwacji UX.
- [ ] Sprawdzono brak danych dostępowych w paczce.

