# Monetization Strategy — Planer pakowania bez zapominania

**Procedura:** model przychodów i ceny  
**Etap:** hipoteza do testu; brak danych o konwersji, retencji, kosztach pozyskania i willingness-to-pay.

## Kontekst rynkowy — założenia, nie dane

- **Użytkownik:** podróżny lub organizator wyjazdu grupowego.
- **Prawdopodobny płatnik:** nieustalony; kandydatem jest organizator, jeśli narzędzie oszczędza mu realny czas lub zapobiega kosztownym brakom.
- **Zachowanie zakupowe:** prawdopodobnie powiązane z konkretnym wyjazdem, co może lepiej pasować do płatności za użycie niż miesięcznej subskrypcji.
- **ACV / ceny konkurencji / konwersja:** nieznane; nie zakładać ich bez badania porównawczego.
- **Największe ryzyko:** wartość może być zbyt mała lub zbyt rzadka, by uzasadnić osobną płatność.

## Jednostka wartości

Najpierw testować **wartość na wyjazd / grupę**, nie liczbę pozycji ani zapytań pogodowych. Kupujący chce doprowadzić do kompletnego i skoordynowanego bagażu. Rozliczenie per uczestnik może zniechęcać do zaproszeń, a billing per użycie API tworzyłby niepotrzebną złożoność.

## Kandydat na model

**Płatność jednorazowa za wyjazd lub zestaw narzędzi dla organizatora** jest hipotezą do przetestowania przed abonamentem. Alternatywa: bezpłatny podstawowy generator, płatne funkcje wspólnej koordynacji i ponownego użycia — wyłącznie jeśli użytkownicy uznają je za warte zapłaty.

Nie wybierać modelu rocznego ani miesięcznego wyłącznie dlatego, że standardowo stosuje się go w SaaS. Najpierw sprawdzić, czy segment ma powtarzalne wyjazdy i wraca do produktu.

## Hipotezy cenowe do testu

Kwoty poniżej są **propozycjami eksperymentalnymi**, nie rekomendacją popartą badaniem rynku. Należy testować kwoty lokalne i prosty zakup; nie budować trzech planów przed uzyskaniem sygnału.

| Wariant | Hipoteza oferty | Co sprawdza |
|---|---|---|
| Darmowa lista | Utworzenie i odhaczenie jednej podstawowej listy | Czy użytkownik dochodzi do wartości bez bariery płatności |
| Jednorazowy zakup | Około **9–19 zł za wyjazd** z udostępnieniem i przypisaniami | Czy konkretna korzyść organizacyjna uzasadnia opłatę w chwili potrzeby |
| Pakiet organizatora | Około **29–49 zł rocznie** za wielokrotne wyjazdy i szablony | Czy organizator ma wystarczająco częsty problem, by płacić ponownie |

Podczas testu pokazać jedną ofertę na osobę lub losować warianty; nie prezentować cen jako ustalonych. Oceniać zakup/depozyt, a nie tylko odpowiedź „to brzmi rozsądnie”.

## Konwersja i paywall

1. Pokaż użytkownikowi wygenerowaną i edytowalną listę przed prośbą o zapłatę.
2. Pozwól zrozumieć podstawową wartość solo.
3. Sprawdź płatne udostępnianie/przypisywanie dopiero wtedy, gdy jest to istotny problem w wywiadach.
4. Nie ograniczaj eksportu lub dostępu do własnej listy w sposób zaskakujący.
5. W momencie płatności wyjaśnij jasno, czy cena dotyczy jednego wyjazdu, okresu czy organizatora.

Nie rekomenduje się na tym etapie forecastu przychodów ani targetu MRR: brakuje bazowych danych o popycie, cenie i częstotliwości użycia.

## Koszty i operacyjne red lines

- Zmierz koszt i warunki dostępu do prognozy przed włączeniem jej do płatnego planu; nie zakładaj darmowego, nieograniczonego API.
- Unikać ręcznej obsługi personalizowanych list, wyjątków i niestandardowych ofert w skali.
- Jeśli płatność odbywa się w UE, sprawdzić obowiązki konsumenckie, podatkowe i zasady zwrotów dla wybranej formy sprzedaży.
- Nie uruchamiać abonamentu bez sygnału, że użytkownicy wracają regularnie.
- Nie budować wielopoziomowych planów, seat-based billing ani rozliczeń za użycie przed walidacją podstawowej transakcji.

## Eksperyment willingness-to-pay

1. Po concierge teście zapytać organizatora o konkretną kwotę, którą faktycznie zapłaciłby za ten wyjazd i dlaczego.
2. Pokazać prostą ofertę z ceną i przyciskiem zakupu lub możliwością przedpłaty; jasno oznaczyć, jeśli produkt jest pilotażowy.
3. Porównać płatność z użyciem darmowej listy: czy użytkownik wraca, zaprasza grupę i aktualizuje przypisania?
4. Osobno sprawdzić, czy pogoda zwiększa konwersję lub wartość, zamiast zakładać, że jest powodem płatności.

## [RISKS]

- Jednorazowy model ogranicza przewidywalność przychodów; subskrypcja z kolei może nie pasować do sezonowego i okazjonalnego użycia.
- Kwoty są jedynie punktami startowymi do testu; błędna cena może dać mylący wynik.
- Użytkownicy mogą korzystać z darmowej alternatywy, nawet gdy doceniają pomysł.
- Integracja pogodowa może zwiększać koszty zmienne i odpowiedzialność bez poprawy konwersji.
- Płatność jednego organizatora może być trudna do uzasadnienia, jeśli korzyść odczuwa cała grupa.

**Następna procedura:** `gtm-strategy` po wyborze segmentu i pierwszych testach ceny; wcześniej przeprowadzić wywiady ICP/JTBD.

**Kluczowe pytanie:** Czy organizatorzy, do których masz dostęp, mają kilka wyjazdów rocznie — czy każdy zakup musiałby być uzasadniony pojedynczym wyjazdem?
