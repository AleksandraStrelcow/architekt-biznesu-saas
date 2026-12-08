# Product Scope — MVP Scoping i User Journey

**Wartość #1:** organizator potrafi przygotować wspólną listę, przypisać odpowiedzialność i przed wyjazdem zobaczyć niegotowe pozycje.

## Bramka przed budową

Najpierw ręczny concierge test z 2–3 realnymi wyjazdami. Jeśli uczestnicy nie aktualizują listy, interfejs realtime nie naprawi braku motywacji. Po pozytywnym teście zbudować webową betę dla **jednego wybranego segmentu i jednego rodzaju wyjazdu**.

### Hipotezy walidacyjne

- Organizator skróci czas przygotowania lub kontroli gotowości.
- Uczestnicy samodzielnie potwierdzą/odhaczą przypisane im elementy.
- Organizer zapłaci za ponowne użycie przepływu na kolejnym terminie.
- Sugestia pogodowa poprawi decyzję o ekwipunku, bez konieczności polegania na niej jako źródle bezpieczeństwa.

## Core Loop

1. Organizator tworzy wyjazd z nazwą, terminem, miejscem i listą uczestników.
2. Wybiera lub klonuje jeden zestaw sprzętu dla potwierdzonego scenariusza.
3. Przydziela pozycje osobom i ustala status.
4. Uczestnicy otwierają prywatne zaproszenie i aktualizują swoje pozycje.
5. Organizator widzi elementy nieprzypisane, niepotwierdzone lub niespakowane.
6. Jeśli prognoza dla daty i miejsca jest dostępna, system pokazuje ograniczoną, wyjaśnioną sugestię do rozważenia.

## Zakres MVP — Tier 1

| Funkcja | Priorytet | Kryterium / ograniczenie |
|---|---|---|
| Utworzenie wyjazdu i składu grupy | Must-have | Jeden organizer, lista uczestników, data i jedno miejsce docelowe |
| Szablon sprzętu | Must-have | 1–3 szablony dla wybranego segmentu; kopiowanie, dodawanie/usuwanie pozycji |
| Przypisanie rzeczy do uczestnika | Must-have | Odpowiedzialność widoczna przy każdym elemencie |
| Status pakowania w czasie rzeczywistym | Must-have | Minimum „do spakowania”, „spakowane”, „problem”; widoczna aktualizacja dla organizatora |
| Zaproszenie uczestników | Must-have | Prywatny dostęp przez zaproszenie; uczestnik nie edytuje cudzych przypisań domyślnie |
| Lista rzeczy nieprzypisanych i nierozwiązanych | Must-have | Jedna odpowiedź na pytanie „co jeszcze blokuje gotowość?” |
| Minimalny alert/sugestia pogodowa | Must-have warunkowo | Jedna lokalizacja, jeden termin w zasięgu prognozy; wyraźny czas aktualizacji i fallback bez prognozy |
| Responsywny web UI | Must-have | Uczestnicy mogą użyć telefonu bez instalacji aplikacji |
| Zapis i klonowanie zakończonych wyjazdów | Should-have | Włączyć tylko, jeśli badania potwierdzą powtarzalne terminy |
| Płatności in-app, wiele planów | Po pilocie | Najpierw wystarczy rozliczenie pilota ręcznie/fakturą zgodnie z uzgodnionym modelem |

## Świadome cięcia

- Wielu typów wyjazdów, personalizacja silnika reguł i generowanie przez AI.
- Inventory całego magazynu, historia konserwacji, skanery i śledzenie lokalizacji sprzętu.
- Chat, komentarze, zaawansowane powiadomienia i dashboardy analityczne.
- Publiczne listy i edytowalne anonimowe linki.
- Aplikacje natywne/offline-first, płatności złożone, role organizacyjne i white-label.
- Oficjalne ostrzeżenia pogodowe lub gwarancje bezpieczeństwa.
- Niezależne konto dla każdego uczestnika, jeśli prywatne zaproszenie o ograniczonym dostępie wystarczy.

## Ścieżka użytkownika i tarcie

| Etap | Czas docelowy (hipoteza) | Wynik użytkownika | Tarcie do pomiaru |
|---|---:|---|---|
| Landing | 10–30 s | Rozumie, że narzędzie koordynuje wspólny sprzęt, a nie tylko tworzy turystyczną checklistę | Czy nagłówek trafia do organizatora, nie podróżnego? |
| Utworzenie wyjazdu | <2 min | Podaje nazwę, datę, miejsce i segment | Czy wymóg wprowadzenia miejsca/daty jest zbyt wczesny? |
| Lista i przypisania | <5 min łącznie do „Aha” | Wybiera szablon, przypisuje co najmniej 3 pozycje lub pozycje uznane za krytyczne przez operatora | Ile pozycji trzeba poprawić? Czy lista jest wiarygodna? |
| Zaproszenie | <2 min | Uczestnicy otwierają listę na telefonie | Ilu zaproszonych nie dołącza? Czy wymaga logowania? |
| Potwierdzanie | Przed wyjazdem | Uczestnicy aktualizują własne pozycje | Ile ręcznych ponagleń nadal wykonuje organizer? |
| Pogoda | Przy dostępnej prognozie | Organizator rozważa zmianę ekwipunku | Czy sugestia została użyta, czy tylko zauważona? |
| Zamknięcie wyjazdu | Po wydarzeniu | Organizator widzi, czy skopiuje zestaw na kolejny termin | Czy powrót jest uzasadniony częstotliwością wyjazdów? |

### Aha moment

**Organizator udostępnia listę, uczestnik samodzielnie aktualizuje przypisaną rzecz, a organizator widzi zmianę bez dodatkowej wiadomości.**

Wygenerowanie listy solo nie dowodzi wartości dla segmentu operacyjnego.

## Minimalne reguły pogodowe

- Prognoza tylko dla jawnie wybranego miejsca i terminu mieszczącego się w dostępnej prognozie.
- Sugestia odwołuje się do konkretnego sygnału danych i ma etykietę „sprawdź/rozważ”, nie „warunki będą”.
- Dla terminu poza horyzontem lub awarii API pokaż brak danych i pozostaw checklistę działającą.
- Nie używać alertu jako ostrzeżenia bezpieczeństwa; kierować do oficjalnych komunikatów i decyzji organizatora.
- Przed komercyjnym użyciem potwierdzić licencję, warunki atrybucji, limity, retencję i koszty dostawcy.

## Metryki i bramki

To cele pilota, nie rynkowe benchmarki. Ustalić je przed rozpoczęciem testu.

- **Time-to-first-shared-list:** czas do utworzenia i udostępnienia listy.
- **Organizer activation:** % organizatorów, którzy przypisują elementy i zapraszają uczestników.
- **Participant activation:** % zaproszonych, którzy samodzielnie aktualizują przypisany status.
- **Readiness:** liczba/udział pozycji bez przypisania lub nierozstrzygniętych przed wyjazdem.
- **Manual coordination:** liczba ponagleń i czas organizatora w porównaniu z jego ostatnim porównywalnym wyjazdem.
- **Repeat / paid:** wybór rozwiązania na kolejny wyjazd i płatny pilot.
- **Weather utility:** odsetek sugestii, które powodują uzasadnioną zmianę listy; śledzić też fałszywe lub nieaktualne sugestie.

Brak danych przy małej próbie raportować jako obserwacje przypadków, nie procenty reprezentujące cały rynek.

## [RISKS]

- Współdzielona lista może być wystarczająca już w Packr; przewaga operacyjna nie jest dowiedziona.
- Błędne statusy lub sugestie mogą pogorszyć zaufanie i zwiększyć koszt supportu.
- Zaproszenia bez kont obniżają friction, ale wymagają bezpiecznego ograniczenia dostępu.
- Pogoda i daty wyjazdu nie są równoważne oficjalnym alertom bezpieczeństwa.
- Zakres MVP przekroczy 4–8 tygodni, jeśli jednocześnie włączymy inventory, wiele segmentów, logowanie uczestników i płatności.

**Następny krok:** przeprowadzić concierge test i na podstawie obserwacji zamrozić jeden segment, zestaw statusów i minimalny mechanizm dostępu.

**Kluczowe pytanie:** Który jeden typ wyjazdu ma zostać pierwszym scenariuszem — i czy masz organizatora, który użyje listy przy najbliższym terminie?
