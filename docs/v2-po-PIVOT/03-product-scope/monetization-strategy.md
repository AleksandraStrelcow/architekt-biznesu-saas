# Product Scope — strategia monetyzacji

**Etap:** hipoteza cenowa przed płatnym pilotem. Nie ma danych o ARPA, CAC, retencji, budżecie kupującego ani gotowości do zapłaty.

## Kto płaci i za jaką wartość

**Hipoteza płatnika:** mały operator lub firma organizująca powtarzalne wyjazdy, nie pojedynczy uczestnik.

**Jednostka wartości do przetestowania:** aktywny wyjazd / organizator / sezon — nie liczba uczestników. Opłata za seat może hamować zapraszanie grupy, a rozliczenie per API call nie odpowiada efektowi biznesowemu.

Wartość musi być widoczna jako: mniej czasu na przygotowanie, mniej braków lub nieporozumień, szybsze wykrycie niegotowych elementów i możliwość powtórzenia sprawdzonego procesu. Nie znamy jeszcze kwoty tych oszczędności.

## Model startowy

### Pilot

- Jeden płatny pilot dla jednego organizatora i najbliższego wyjazdu.
- Ograniczony zakres: jeden typ wyjazdu, szablon, przypisania, statusy i podstawowy widok gotowości.
- Najpierw ręczna faktura/rozliczenie w uzgodnionej formie; nie kodować billing stacku przed dowodem.
- Określić datę, grupę testową, zakres danych i warunki zakończenia.

### Potencjalny produkt po pilocie

Najprostszy kandydat to plan dla **organizatora**, limitowany aktywnymi wyjazdami lub zestawami. Dopiero gdy organizatorzy używają produktu regularnie, rozważyć abonament. Jeśli problem występuje tylko okazjonalnie, przetestować opłatę za konkretny wyjazd zamiast wymuszać MRR.

## Hipotezy cenowe — do walidacji

Kwoty są propozycjami testowymi dla rynku polskiego, a nie wynikiem badania rynku ani porównaniem cenników konkurencji B2B.

| Wariant testu | Oferta | Cel |
|---|---|---|
| Opłata za pojedynczy wyjazd | 49–149 zł za wyjazd/grupę | Sprawdzić, czy koszt uzasadnia oszczędność przy jednym terminie |
| Plan organizatora | 99–299 zł miesięcznie za limit aktywnych wyjazdów | Sprawdzić, czy segment obsługuje wiele terminów i widzi ciągłą wartość |
| Płatny sezon/pilot | Indywidualnie z góry określona opłata za pilotaż | Zebrać dowód budżetu i użycia przed standaryzacją cennika |

Nie prezentować wszystkich opcji jako gotowych planów. Najpierw rozmowa o ostatnim koszcie, potem jedna oferta z jasno określoną ceną. Dla B2B uwzględnić proces zakupu i fakturowania.

## Mechanizm konwersji

1. Pokaż wartość przez rzeczywisty pilot, nie agresywny paywall.
2. Zorganizuj płatność w momencie, gdy operator widzi, że grupa i statusy działają.
3. Przed kolejnym terminem zaoferuj płatny plan tylko wtedy, gdy operator chce sklonować poprzedni proces.
4. Nie ograniczaj dostępu uczestników przez indywidualne opłaty.
5. Udokumentuj podstawę ceny: czas zaoszczędzony, braków unikniętych lub koszt koordynacji.

## Co musi się wydarzyć przed subskrypcją

- Wykazanie, że ten sam organizator prowadzi kolejne wyjazdy i wraca.
- Potwierdzenie, że kolejny termin łatwiej przygotować z szablonu niż z arkusza.
- Co najmniej kilka płatnych pilotów lub jawnych zakupów w jednym ICP.
- Koszt supportu i API pogody nie pochłania przychodu.

Nie prognozować MRR ani konwersji bez tych danych. Nie ekstrapolować cen konsumenckiego Packr na segment organizatorów.

## Koszty i ograniczenia

- Koszt API pogodowego i komercyjna licencja zależą od wybranego dostawcy oraz sposobu użycia; potwierdzić cennik i zasady przed sprzedażą.
- W przypadku sprzedaży B2B w UE ustalić fakturowanie, podatki i warunki umowy z księgowym/prawnikiem.
- Unikać custom cenników, SLA i dedykowanych integracji przed powtarzalnym produktem.
- Wycena powinna uwzględniać onboarding organizatora i pomoc przy szablonach — jeśli te czynności wymagają pracy ręcznej, uwzględnić ją w marży.

## [RISKS]

- Cena może być wyższa niż koszt obecnego arkusza i czatu, szczególnie gdy problem jest rzadki.
- Organizator może mieć użytkowników, ale brak budżetu decyzyjnego lub uprawnień do zakupu.
- Płatność jednorazowa nie tworzy przewidywalnego SaaS; abonament bez częstego użycia będzie anulowany.
- Koszt meteorologii i wsparcia może przewyższyć przychód z małego operatora.
- Podane widełki to tylko testowe punkty wejścia i mogą być nieadekwatne do segmentu.

**Następny krok:** przed planem cennika przeprowadzić 5–10 wywiadów o budżecie oraz sprzedać płatny pilot.

**Kluczowe pytanie:** Czy możesz zapytać operatora nie tylko „ile zapłacisz?”, ale zaproponować konkretny płatny pilot na jego najbliższy wyjazd?
