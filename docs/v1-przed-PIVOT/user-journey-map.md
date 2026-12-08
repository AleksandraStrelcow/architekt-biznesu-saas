# User Journey Map — Planer pakowania bez zapominania

**Procedura:** ścieżka od wejścia do wartości  
**Scenariusz:** organizator tworzy i udostępnia checklistę wspólnego ekwipunku.

> To projektowana ścieżka. Podane cele są hipotezami do pomiaru, nie wynikami telemetrycznymi.

## Sukces użytkownika

**Organizator tworzy w mniej niż 5 minut listę dla konkretnego wyjazdu, przypisuje co najmniej jedną wspólną rzecz i widzi, że uczestnik samodzielnie aktualizuje jej status.**

To mocniejszy sygnał wartości niż samo wygenerowanie checklisty, bo sprawdza kluczowy wyróżnik i zachowanie grupy.

## Mapa 7 etapów

| Etap | Cel użytkownika | Działanie produktu | Tarcie / ryzyko | Aha moment / pomiar |
|---|---|---|---|---|
| **1. Landing (0–30 s)** | Zrozumieć, czy aplikacja rozwiązuje jego konkretny problem | Jednoznaczna obietnica: „Podziel wspólny ekwipunek i zobacz, czego jeszcze brakuje” | Ogólny przekaz o „inteligentnym pakowaniu”; obietnica pogody odciąga od głównego problemu | Kliknięcie CTA po zrozumieniu korzyści; mierzyć landing → rozpoczęcie listy |
| **2. Start (cel: <1 min)** | Zacząć bez zbędnej rejestracji | Najpierw formularz wyjazdu; konto dopiero gdy potrzebny zapis lub współpraca | Wymuszona rejestracja i długi onboarding przed wartością | Użytkownik widzi podstawowe parametry; mierzyć start → wygenerowanie |
| **3. Dane wejściowe (cel: 1–2 min)** | Podać minimum potrzebnych informacji | Długość i jeden zweryfikowany typ wyjazdu; opcjonalny środek transportu, gdy jego wpływ będzie potwierdzony | Zbyt wiele pytań, niejasna data/miejsce pogody, brak wyboru odpowiadającego realnemu wyjazdowi | Formularz kończy się bez pomocy; mierzyć porzucenia pól |
| **4. Generowanie (cel: kilka sekund)** | Otrzymać listę, a nie oglądać konfigurację | Regułowa lista pogrupowana w kategorie, z jasnym oznaczeniem sugestii | Zbyt długa lub generyczna lista; brak wyjaśnienia, dlaczego pozycja się pojawiła | Lista jest zrozumiała i wymaga niewielu korekt; mierzyć czas do pierwszego wyniku oraz liczbę edycji |
| **5. Aha: edycja i przypisanie (cel: do 5 min łącznie)** | Uczynić listę użyteczną dla własnej grupy | Dodawanie/usuwanie rzeczy, przypisanie wspólnego wyposażenia i prosty link do uczestników | Zaproszenie wymaga kont; niejasne prawa do zmian; uczestnicy nie otwierają linku | Co najmniej jedna rzecz ma właściciela, a uczestnik aktualizuje status; mierzyć organizatorów osiągających ten stan |
| **6. Pakowanie i powrót** | Szybko sprawdzić, co spakowane i czego brakuje | Widoczny status listy i przypisania; przypomnienia tylko po potwierdzeniu potrzeby | Lista staje się nieaktualna; nadmierne powiadomienia; grupa wraca do czatu | Uczestnik sam dokonuje kolejnej aktualizacji; mierzyć aktywność w okresie przed wyjazdem |
| **7. Kolejny wyjazd / płatność** | Ponownie użyć działającego rozwiązania albo zapłacić za jasną korzyść | Klonowanie szablonu po potwierdzeniu powtarzalności; oferta opisana jako płatność za wyjazd lub plan organizatora | Użytkownik nie ma kolejnego wyjazdu; paywall blokuje jego własną listę; niejasna jednostka ceny | Ponowne użycie lub rzeczywista transakcja; mierzyć retencję kohorty wyjazdowej i zakup, nie tylko kliknięcie |

## Pogoda jako gałąź, nie przeszkoda

Pogodę pytać dopiero wtedy, gdy użytkownik poda miejsce i datę; te pola mogą obniżyć aktywację. Jeżeli prognoza jest dostępna, pokazać źródło i czas aktualizacji oraz ująć wynik jako sugestię do rozważenia. Jeżeli prognozy dla terminu nie ma, nie udawać pewności ani nie blokować checklisty.

Eksperyment: porównać w concierge lub prototypie zachowanie listy bez pogody i z jedną czytelną sugestią. Sprawdzić, czy użytkownik faktycznie zmienia zawartość bagażu.

## Kluczowe tarcie do rozwiązania

**Największe ryzyko ścieżki:** uczestnicy nie dołączą lub nie zmienią statusu. Wtedy organizator nadal musi śledzić wszystko ręcznie, a wspólna lista nie dostarcza obiecanej wartości.

Minimalizować tarcie: link otwierany bez aplikacji i bez obowiązkowego konta, przy jednoczesnym ograniczeniu dostępu do osób posiadających link. Przed produkcyjnym udostępnieniem ocenić ryzyko prywatności i przypadkowego przekazania linku.

## Metryki do pierwszego testu

| Metryka | Definicja | Cel eksperymentalny |
|---|---|---|
| Start → lista | Użytkownicy rozpoczynający, którzy zobaczą wygenerowaną listę | Zmierzyć bazę; znaleźć konkretne pola porzuceń |
| Time-to-first-list | Czas od wejścia do listy | Hipoteza: <5 min |
| Lista → udostępnienie | Organizatorzy, którzy udostępnili listę | Zmierzyć w concierge; nie traktować jako dowodu retencji |
| Uczestnik → aktualizacja | Zaproszeni uczestnicy zmieniający status samodzielnie | Kluczowy test współpracy |
| Ponowne użycie | Organizator ponownie wybiera produkt przy kolejnym wyjeździe | Mierzyć kohortowo, uwzględniając czas do następnej podróży |
| Płatność | Rzeczywista płatność lub przedpłata | Zmierzyć po pokazaniu konkretnej wartości i ceny |

Nie stosować mechanicznie codziennej retencji do produktu używanego wokół wyjazdu. Okno pomiaru powinno uwzględniać datę podróży.

## Quick wins do testu

1. Zamiast rozbudowanego onboardingu od razu poprosić o minimalne dane potrzebne do listy.
2. Udostępnić listę jako prosty link; testować działanie uczestnika bez instalacji aplikacji.
3. Rozdzielić pomiar podstawowej checklisty, przypisań grupowych i sugestii pogodowej, by ustalić, która funkcja wnosi wartość.

## [RISKS]

- Krótka ścieżka do wygenerowania listy nie oznacza, że uczestnicy ją uzupełnią ani że ktoś za nią zapłaci.
- Link bez konta zmniejsza tarcie, ale wymaga świadomej decyzji o prywatności i edycji.
- Prognoza może nie być dostępna lub wystarczająco wiarygodna dla terminu; nie może blokować sukcesu podstawowej ścieżki.
- Rzadkie wyjazdy wydłużają pomiar powrotu; krótki test nie pozwoli ocenić retencji długoterminowej.

**Następna procedura:** `mvp-scoping` dla potwierdzonego etapu współdzielenia; po potwierdzeniu płatności — `gtm-strategy` dla wybranego segmentu.

**Kluczowe pytanie:** Czy głównym momentem wartości ma być szybkie stworzenie osobistej listy, czy potwierdzenie przez grupę, kto bierze wspólny ekwipunek?
