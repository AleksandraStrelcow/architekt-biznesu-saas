# Feasibility — stack, zasoby i Go-To-Market

**Etap:** analiza przedwykonawcza dla solo developera. Brak danych o doświadczeniu autora, dostępnych godzinach, budżecie, kraju sprzedaży i wybranym dostawcy pogody; estymacje są orientacyjne.

## Rekomendacja wykonawcza

1. Zacząć od concierge, nie od aplikacji produkcyjnej.
2. Jeśli płatny pilot i użycie grupowe zostaną potwierdzone, zbudować responsywną aplikację webową jako modularny monolit.
3. Utrzymać jeden przepływ, jeden segment i jedną integrację pogodową.
4. Nie budować natywnego klienta, inwentaryzacji magazynowej, AI ani enterprise permission systemu w pierwszym wydaniu.

## Proponowany stack

Preferować stack znany twórcy. Jeśli nie ma mocnej preferencji: **Next.js + TypeScript, PostgreSQL/Supabase (auth i synchronizacja), hosting zarządzany, jeden dostawca e-mail, lekkie logowanie błędów**.

| Warstwa | Propozycja | Powód / ryzyko |
|---|---|---|
| UI | Responsywna aplikacja webowa | Dostęp z telefonu przez zaproszenie, bez instalowania natywnej aplikacji |
| API / logika | Jeden backend w tym samym monolicie | Reguły, uprawnienia, statusy i wywołania pogody w jednym miejscu |
| Dane | PostgreSQL managed | Relacje: organizacje, wyjazdy, osoby, elementy, przypisania i statusy |
| Auth | Hosted auth dla organizatora; dla uczestnika zaproszenie ograniczone do własnego zakresu | Ogranicza friction, ale wymaga bezpiecznych, odwoływalnych tokenów i kontroli dostępu |
| Realtime | Mechanizm zarządzany platformy bazy/hostingu | Status powinien być widoczny organizatorowi; testować limity i semantykę konfliktów |
| Pogoda | Najpierw Open-Meteo w prototypie; przed sprzedażą weryfikacja licencji/atrybucji i SLA albo wybór dostawcy komercyjnego | Publiczna dokumentacja opisuje prognozę do 16 dni; strona cennika rozróżnia użycie open-access i komercyjne licencje. Nie zakładać bezpłatnego użycia komercyjnego bez sprawdzenia warunków |
| E-mail | Jeden provider do zaproszeń i magic links | Mniej serwisów i supportu |
| Płatności | Ręcznie dla pilota; po walidacji wybrać procesor odpowiedni dla B2B/EU | Nie implementować billing bez udowodnionej transakcji |
| Telemetria | Podstawowe eventy i error tracking | Mierzyć aktywację organizatora/uczestnika i błędy synchronizacji |

### Źródła techniczne i ograniczenia pogody

- [Open-Meteo — dokumentacja prognozy](https://open-meteo.com/en/docs) deklaruje dostęp do prognoz do 16 dni, zależnie od lokalizacji/modelu.
- [Open-Meteo — cennik/licencja](https://open-meteo.com/en/pricing) opisuje komercyjną licencję, limity i płatne plany. Zweryfikować obowiązujące warunki, atrybucję, retencję i dozwolone użycie przed produkcyjnym wdrożeniem.
- Prognoza nie jest oficjalnym ostrzeżeniem bezpieczeństwa. Użytkownik musi widzieć czas aktualizacji, granice prognozy i odnośnik do źródeł/komunikatów oficjalnych.

### Minimalny model danych

- `Organization` — operator i właściciel workspace.
- `Trip` — nazwa, lokalizacja, termin, status wydarzenia.
- `Participant` — osoba przypisana do konkretnego wyjazdu.
- `Template` i `TemplateItem` — powtarzalne zestawy ekwipunku.
- `TripItem` — nazwa, ilość, kategoria, przypisany uczestnik i stan.
- `WeatherSnapshot` — źródło, miejsce, czas pobrania, okres prognozy; nie traktować jako prawdy trwałej.

To konceptualny schemat, nie powód do budowy rozbudowanego ORM lub warstwy mikroserwisów.

## Bezpieczeństwo i niezawodność

- Wszystkie rekordy wyjazdów ograniczyć do organizacji i zaproszonych uczestników; testy negatywne dostępu są warunkiem pilota.
- Zaproszenia tokenowe muszą być ograniczone zakresem, możliwe do odwołania i nieujawniać danych w publicznych indeksach/logach.
- Nie zbierać danych szczególnych ani informacji o zdrowiu uczestników w MVP.
- Ustalić retencję i usuwanie danych po wyjeździe; nie przechowywać lokalizacji uczestników w czasie rzeczywistym.
- HTTPS, sekrety w managerze środowiska, kopie zapasowe bazy, monitoring błędów i ograniczanie nadużyć API.
- Sprawdzić RODO, role administratora/podmiotu przetwarzającego, politykę prywatności i warunki zaproszeń przed publicznym uruchomieniem.
- Nie deklarować gwarantowanej synchronizacji offline ani 99.9% dostępności bez testów i planu operacyjnego.

## Zasoby i estymacja

Estymacja zakłada jednego developera znającego już wybrany stack, interfejs webowy, jedną grupę pilotażową oraz brak wymagań enterprise. Wartości są zakresem planistycznym, nie obietnicą.

| Praca | Szacunek |
|---|---:|
| Rozmowy, obserwacja i concierge pilota | 20–35 h |
| Model danych, auth i granice dostępu | 20–35 h |
| Wyjazd, szablony, przypisania i statusy | 35–55 h |
| Współdzielony widok i synchronizacja | 20–35 h |
| Minimalna integracja prognozy i fallback | 12–24 h |
| Responsywny UX, onboarding i landing | 20–35 h |
| QA, backupy, monitoring, privacy basics | 18–30 h |
| **Suma robocza** | **145–249 h** |

Niepewność przed badaniami jest wysoka. Dodać 20–30% bufora na edge cases, pocztę i dostęp do list. Przy 20 h tygodniowo to ok. 9–16 tygodni pracy, więc **pełny zakres nie mieści się bezpiecznie w 4–8 tygodniach**. Aby zmieścić betę w 4–8 tygodniach, ograniczyć ją do jednego przepływu, rozważyć bezpłatne zaproszenie bez realtime lub przesunąć pogodę po potwierdzeniu jej wartości. Nie obniżać bezpieczeństwa dostępu.

### Koszty

- Najpierw uruchomić prototyp na darmowych/rozwojowych planach, bez obiecywania ich dostępności produkcyjnej.
- Przed pilotem zebrać aktualne cenniki hostingu, bazy, e-maili i komercyjnej prognozy; nie ustalać budżetu na podstawie niezweryfikowanego „free tier”.
- Założyć ograniczony budżet na testy nabycia/rozmowy; nie kupować reklam na szeroki rynek.
- Nie ma wiarygodnej estymacji break-even bez ceny, CAC, opłat API i supportu.

## Zewnętrzne integracje — priorytet

| Integracja | Priorytet | Uwagi |
|---|---|---|
| Prognoza pogody | Must-test, nie safety-critical | Ograniczyć do miejsca/daty i horyzontu dostawcy; weryfikować licencję i fallback |
| E-mail / invite | Must-have przy cyfrowym pilocie | W concierge można zapraszać ręcznie |
| Map/geocoding | Opcjonalne | W MVP dopuścić wyszukiwanie lub ręczne miejsce, jeśli mapowanie podnosi koszt |
| Płatności | Po pierwszych zamówieniach | Ręczna faktura pilota może wystarczyć do testu |
| Kalendarze, Spond, CRM, WhatsApp | Cut | Brak dowodu, że integracje te są warunkiem zakupu |

## GTM — pierwsze 90 dni

### Pozycjonowanie robocze

> „Jedno miejsce, w którym organizator wyjazdu grupowego przypisuje wspólny sprzęt, widzi gotowość uczestników i wykrywa braki przed terminem.”

Nie używać haseł „jedyna aplikacja z pogodą i współdzieleniem” — Packr publicznie opisuje te funkcje. Wartość operatora musi być udowodniona.

### Kanały priorytetowe

1. **Outreach bezpośredni:** lista 20–30 operatorów wybranego segmentu; zaproszenie do rozmowy o ich ostatnim wyjeździe, nie masowy pitch.
2. **Pilot przez kontakty branżowe:** lokalne organizacje outdoor, operatorzy obozów dla dorosłych, przewodnicy lub wypożyczalnie sprzętu — po ustaleniu właściwego segmentu.
3. **Treść użyteczna:** darmowy szablon checklisty dla konkretnego rodzaju wyjazdu jako narzędzie do rozmów i lead capture. Nie inwestować od razu w szerokie SEO.

Płatne reklamy szerokie dopiero po sygnale, że segment konwertuje; CAC może zjeść niską cenę.

### Plan i bramki

| Okres | Działanie | Sygnał decyzyjny |
|---|---|---|
| Dni 1–14 | 10 wywiadów, analiza procesu, wybór jednego segmentu i jednego terminu | Czy powtarzają się realne koszty/braki, czy tylko deklaracje? |
| Dni 15–30 | Concierge z 2–3 grupami; ręczne szablony, przypisania i statusy | Czy uczestnicy aktualizują bez ręcznego śledzenia organizatora? |
| Dni 31–45 | Oferta płatnego pilota z konkretnym zakresem; test gotowości do zapłaty | Co najmniej jeden realny zakup/przedpłata jako mocny, ale nadal wstępny sygnał |
| Dni 46–75 | Jeśli pilot płatny: web beta w minimalnym zakresie; pomiar czasu i błędów | Czy użycie faktycznie skraca pracę i spełnia access/security checks? |
| Dni 76–90 | Kolejny termin, klonowanie procesu, decyzja o planie organizerowym | Czy ten sam operator wraca i chce ponownie zapłacić? |

### KPI pilota

- Liczba rozmówców z jednego segmentu i liczba konkretnych przykładów z ostatnich wyjazdów.
- Odsetek zaproszonych uczestników, którzy samodzielnie zmieniają status.
- Czas organizatora na przygotowanie i przypominanie, przed/po w porównywalnym procesie.
- Braki/duplikaty wykryte przed wyjazdem; opisać kontekst, nie uogólniać małej próby.
- Płatny pilot oraz powtórne użycie przez tego samego operatora.
- Czas supportu i błędy dostępu na wyjazd.

## Ryzyka i mitygacje

| Ryzyko | Wpływ | Mitigacja |
|---|---|---|
| Packr wystarcza dla klienta | Krytyczny | Skupić się na workflow operatora wielu wyjazdów; przetestować różnicę w realnym procesie |
| Uczestnicy nie używają narzędzia | Krytyczny | Concierge przez istniejący kanał grupy; test linku bez konta |
| Prognoza zbyt daleka/zmienna | Średni/wysoki | Horyzont i czas aktualizacji widoczne; fallback i oficjalne źródła bezpieczeństwa |
| Wymagania organizatorów rozjeżdżają zakres | Wysoki | Jeden segment, jawne cięcia, limit konfiguracji |
| Dane dostępu wyciekną między grupami | Krytyczny | Izolacja danych, testy uprawnień, odwoływalne zaproszenia |
| Support niweluje przychód | Wysoki | Mierzyć manual hours/wyjazd i standaryzować szablony |

## [RISKS]

- Budowa technologiczna jest wykonalna, ale problem i płatnik pozostają niezweryfikowani.
- Realtime + prywatne zaproszenia to źródło złożoności; „udostępnij link” nie może osłabić izolacji danych.
- Koszt i legalność użycia komercyjnego danych pogodowych wymagają bezpośredniego potwierdzenia u dostawcy.
- Estymacja 145–249 h może wzrosnąć przy wielu rolach, wielu typach wyjazdów lub offline.
- Plan GTM zależy od dostępu do operatorów; kanału nie można zakładać na podstawie samej listy potencjalnych partnerów.

**Następny krok:** przed rozpoczęciem implementacji uzyskać dostęp do operatora pilota, ustalić granice danych i potwierdzić warunki komercyjne API pogody.

**Kluczowe pytanie:** Czy priorytetem jest najpierw pilot z profesjonalnym operatorem, czy test prywatnej grupy znajomych — i do którego masz realny dostęp?
