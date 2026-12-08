# MVP Scoping — Planer pakowania bez zapominania

**Cel:** sprawdzić, czy organizatorzy wyjazdów grupowych użyją współdzielonej listy do przypisania i odhaczenia wspólnego ekwipunku.

## Decyzja przed budową

Nie zaczynać od pełnej aplikacji. Najpierw przeprowadzić concierge test dla kilku rzeczywistych grup. Największą niewiadomą nie jest implementacja reguł, tylko zachowanie: czy uczestnicy użyją wspólnej listy i czy organizator uzna ją za lepszą niż czat.

**Hipoteza biznesowa:** organizator wyjazdu grupowego wróci do rozwiązania i zapłaci, jeśli pozwoli ono szybko przygotować adekwatną listę oraz uniknąć braków we wspólnym wyposażeniu.  
**Hipoteza wartości:** pierwsza kompletna lista może powstać w mniej niż 5 minut.  
**Status:** obie hipotezy są niezweryfikowane.

## Core Loop

1. Organizator wybiera jeden scenariusz wyjazdu i liczbę dni.
2. Otrzymuje krótką, edytowalną checklistę z kategorii.
3. Dodaje lub usuwa pozycje i przypisuje wspólny sprzęt uczestnikom.
4. Uczestnicy otwierają listę i aktualizują status spakowania.
5. Organizator widzi, co pozostało bez osoby lub statusu.

## Zakres MVP

### Tier 0 — test bez aplikacji

- Jedna prosta, ręcznie tworzona lista dla 3 grup.
- Udostępnienie przez istniejący, łatwo dostępny dokument lub prostą makietę.
- Ręczne przypisywanie wspólnych rzeczy.
- Krótki follow-up po wyjeździe: użycie, braki, problemy, chęć ponownego użycia i płatności.

**Warunek przejścia:** uczestnicy korzystają bez ciągłego przypominania, a organizator chce użyć listy ponownie. Sama aprobata pomysłu nie wystarcza.

### Tier 1 — najmniejszy działający produkt po sygnale z concierge

| Funkcja | Priorytet | Uzasadnienie / ograniczenie |
|---|---|---|
| Wybór długości i jednego zweryfikowanego typu wyjazdu | Must-have | Wejście do prostej, deterministycznej listy; nie implementować od razu wszystkich wariantów. |
| Reguły generowania checklisty według parametrów | Must-have | Jawne, testowalne reguły z możliwością edycji wyniku; bez „magicznego” AI. |
| Kategorie i podstawowe pozycje | Must-have | Umożliwiają szybkie skanowanie; ograniczyć liczbę kategorii do tych używanych w teście. |
| Dodawanie/usuwanie własnych pozycji | Must-have | Użytkownik może naprawić niepełną sugestię bez oczekiwania na aktualizację reguł. |
| Odhaczanie statusu | Must-have | Potrzebne do sprawdzenia, czy lista wspiera faktyczne pakowanie. |
| Wspólny link do listy i przypisanie pozycji do uczestnika | Must-have warunkowo | Kluczowe dla hipotezy pivotu. Zacząć od prostego linku i minimum uprawnień; nie budować rozbudowanych ról. |
| Zapis i klonowanie szablonu | Post-MVP / szybki test ręczny | Wartość przy kolejnych podobnych wyjazdach, ale trzeba najpierw potwierdzić powrót. |
| Wybór środka transportu | Post-MVP | Wpływ na zawartość listy nie został wykazany; dopisać dopiero po przykładach użytkowników. |
| Pogoda dla miejsca i daty | Post-MVP, testować concierge | Zewnętrzna zależność i ryzyko nieaktualnej prognozy. Sprawdzić najpierw, czy sugestia zmienia zachowanie. |
| Pełne konta uczestników, czat, powiadomienia, rozbudowane uprawnienia | Cut | Koszt operacyjny i wdrożeniowy przed potwierdzeniem powtarzalnego użycia. |
| Aplikacje natywne, zaawansowane rekomendacje, dziesiątki typów wyjazdu | Cut | Nie są potrzebne do weryfikacji podstawowej hipotezy. |

## Test pogodowy

Nie obiecywać precyzyjnego ostrzeżenia bez lokalizacji, daty i informacji o granicach prognozy. W concierge można ręcznie pokazać propozycję w rodzaju „Prognoza wskazuje chłodny, deszczowy wieczór — rozważ kurtkę przeciwdeszczową”, podając czas aktualizacji i źródło. Obserwować, czy użytkownik dodaje rzecz i czy uznaje sugestię za pomocną. Nie traktować tego jako porady gwarantującej warunki.

Do produktu wprowadzać dopiero po potwierdzeniu, że integracja ma dostęp do wiarygodnych danych dla terminu/miejsca użytkownika oraz że jej utrzymanie i warunki dostawcy są akceptowalne.

## Metryki i bramki decyzyjne

Przed rekrutacją ustalić bazę i liczbę testów; przykładowe cele są **proponowanymi kryteriami eksperymentu, nie benchmarkami rynkowymi**:

- **Time-to-first-list:** cel poniżej 5 minut od wejścia do gotowej listy.
- **Aktywacja:** odsetek organizatorów, którzy udostępniają listę i przypisują co najmniej jedną wspólną rzecz.
- **Współpraca:** odsetek zaproszonych uczestników, którzy samodzielnie otwierają listę i zmieniają status.
- **Powrót:** ponowne użycie podczas kolejnego rzeczywistego wyjazdu; mierzyć w oknie adekwatnym do terminu podróży, nie zakładać dziennej retencji.
- **Wartość:** liczba zapomnianych/zdublowanych przedmiotów i czas przypominania — deklaracje zestawić z konkretnymi przykładami.
- **Płatność:** przedpłata, zakup pilota lub inny mocny sygnał; nie utożsamiać zapisu na listę mailingową z willingness-to-pay.

Próg „go” ustalić przed testem i odnieść do kosztu pozyskania oraz częstotliwości wyjazdów badanej niszy.

## Czas i walidacja

Nie podawać wiarygodnej estymacji budowy bez wyboru platformy i zakresu technicznego. Najpierw ograniczyć zakres concierge. Jeśli sygnał uzasadni aplikację, utrzymać pierwszy release w horyzoncie 4–8 tygodni z naciskiem na pętlę lista → przypisanie → status, nie infrastrukturę.

Nie budować płatności zanim nie będzie dowodu, za co użytkownik chce płacić. W teście sprawdzić chęć zakupu lub przedpłaty; decyzja o billingzie dopiero potem.

## [RISKS]

- Główny differentiator (pogoda + wspólne przypisywanie) może zwiększyć koszt szybciej niż wartość.
- Link udostępniania wymaga przemyślenia dostępu; łatwość zaproszenia nie może oznaczać publicznego ujawnienia prywatnej listy.
- Reguły mogą być nietrafne; edycja ręczna i jawność sugestii są konieczne.
- Sporadyczny charakter podróży komplikuje pomiar powrotów i subskrypcję.
- Metryki z małego testu są diagnostyczne, nie reprezentatywne.

**Następna procedura:** `user-journey-map` dla potwierdzonego scenariusza; równolegle `monetization-strategy` dopiero po mocniejszym sygnale wartości.

**Kluczowe pytanie:** Czy zgadzasz się najpierw przetestować ręcznie wspólną listę z kilkoma grupami, zanim powstaną konta, synchronizacja i integracja pogodowa?
