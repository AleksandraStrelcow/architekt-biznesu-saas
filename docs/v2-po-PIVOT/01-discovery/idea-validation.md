# Discovery — walidacja pomysłu i decyzja GO

**Produkt:** narzędzie do koordynacji wspólnego ekwipunku i logistyki wyjazdów grupowych
**Data analizy:** 2026-12-08
**Etap:** idea / przed walidacją klientami

## Werdykt

# GO — wyłącznie do ograniczonej walidacji problemu i pilota

To jednoznaczne GO na **30-dniowy eksperyment walidacyjny**: rozmowy z organizatorami, concierge test dla rzeczywistej grupy oraz test konkretnej oferty płatnego pilota. Nie jest to GO na pełną aplikację, rezygnację z innych źródeł dochodu ani skalowanie.

GO jest zasadne tylko przy węższym problemie organizacyjnym: **jak przygotować zestaw wspólnego sprzętu, przypisać odpowiedzialność wielu osobom i przed wyjazdem zobaczyć, co nie jest gotowe**. Sama checklista, prognoza i współdzielenie są już obecne w produktach konsumenckich.

## Teza do sprawdzenia

Mały profesjonalny organizator powtarzalnych wyjazdów grupowych traci czas lub ponosi koszt, gdy sprzęt, odpowiedzialność i status pakowania są rozproszone między czatem, arkuszami i pamięcią uczestników. Zapłaci za rozwiązanie tylko wtedy, gdy skróci przygotowanie **lub** ograniczy braki i pozwoli obsłużyć kolejne wyjazdy z powtarzalnego szablonu.

### Dlaczego nie GO dla szerokiego produktu konsumenckiego

[Packr](https://packr.app/) publicznie opisuje listy zależne od pogody, listy dla wielu podróżnych, wspólne przedmioty, współdzielenie i synchronizację. Jego publiczny cennik podaje plan darmowy oraz Premium za 2,99 USD miesięcznie, 19,99 USD rocznie lub 49,99 USD jednorazowo (ceny na stronie mogą zależeć od kraju i ulegać zmianie). Ogólny planer dla znajomych lub rodzin wchodziłby więc w bezpośrednią konkurencję z gotowym produktem o niskiej cenie konsumenckiej.

## Stress test: pięć filtrów

| Filtr | Ocena | Wniosek |
|---|---|---|
| **Distribution Hell** | Wysokie ryzyko | Użytkownicy wyjazdów konsumenckich są rozproszeni, a użycie jest epizodyczne. Mały organizator z powtarzalnymi wydarzeniami jest łatwiejszy do wskazania i bezpośredniego kontaktu, ale dostęp do niego i koszt pozyskania pozostają nieznane. |
| **Feature, Not a Product** | Krytyczne dla wersji ogólnej | Generator, pogoda i lista grupowa nie tworzą wyróżnika — Packr reklamuje te elementy. Hipotezę przewagi trzeba oprzeć na pracy organizatora wielu grup: szablony zestawów, odpowiedzialność, status gotowości oraz operacyjna powtarzalność. |
| **The Support Trap** | Umiarkowane/wysokie | Różne rodzaje sprzętu, zmiany składu grupy, pogoda i oczekiwanie synchronizacji mogą mnożyć wyjątki. Ograniczyć pilota do jednego typu wyjazdu i jednego przepływu. |
| **Nice-to-Have Vitamin** | Niezweryfikowane | Zapomniany przedmiot może być drobną niedogodnością, ale brak sprzętu na komercyjnym wyjeździe może zakłócić program lub wymagać zakupu zastępczego. Nie znamy częstotliwości ani kosztu takich zdarzeń. |
| **Zero-Moat** | Wysokie | Checklisty i przypisania można skopiować. Potencjalną obroną może być sprawdzony przepływ przygotowania wielu wyjazdów, szablony dopasowane do konkretnego segmentu i integracja z operacyjną rutyną — żadna z tych przewag nie jest jeszcze potwierdzona. |

## Czerwone flagi

1. **Silny bezpośredni konkurent:** Packr pokrywa dużą część listy funkcji pierwotnego konceptu.
2. **Segment nadal za szeroki:** obóz, rejs, góry i firmowy offsite mają inne role, wyposażenie, harmonogramy i ryzyko.
3. **Nieudowodniona gotowość do zapłaty:** brak wywiadów, płatnych pilotaży i danych o budżecie kupującego.
4. **Rzadkie użycie u znajomych, częstsze u operatora:** to przewaga hipotezy B2B, nie fakt.
5. **Pogoda może być ryzykiem zaufania:** krótkoterminowa prognoza nie zastępuje komunikatów oficjalnych ani decyzji bezpieczeństwa.

## Yellow flags

- Uczestnicy mogą nie otworzyć linku lub nie aktualizować statusu, zmuszając organizatora do ręcznej pracy.
- Dostosowanie do różnych rodzajów wyjazdu może wymagać ręcznej konfiguracji i supportu.
- Współdzielenie danych osób i harmonogramu wyjazdu wymaga zasad dostępu, usuwania danych i prywatności.
- Pogoda ogranicza się do dostępnego horyzontu prognozy; planowanie daleko naprzód nie może przedstawiać prognozy jako pewnej.

## Scenariusz porażki

Autor buduje rozbudowany system szablonów, zaproszeń, synchronizacji i pogodowych powiadomień. Organizatorzy mówią, że produkt jest przydatny, lecz nie zmieniają dotychczasowego procesu i nie płacą. Packr wystarcza grupom rekreacyjnym, a profesjonaliści rozwiązują specyficzne braki arkuszem i krótką odprawą. Koszt dopracowania różnych kategorii i obsługi rośnie szybciej niż liczba powtarzalnych klientów.

## Bezpieczny eksperyment — 30 dni

1. **Dni 1–7:** wybrać jeden segment (np. mały operator wyjazdów outdoorowych dla dorosłych) i przeprowadzić 10 rozmów o ostatnim konkretnym wyjeździe.
2. **Dni 8–14:** przygotować ręcznie szablon ekwipunku i listę przypisań dla 2–3 organizatorów; nie budować integracji.
3. **Dni 15–24:** użyć listy przy realnym wyjeździe; obserwować, kto uzupełnia status i co nadal musi robić organizator ręcznie.
4. **Dni 25–30:** zaproponować płatny kolejny pilot z zakresem i ceną; odnotować zakup, przedpłatę lub odmowę z konkretnym powodem.

### Kryteria kontynuacji

- W co najmniej kilku rozmowach pojawiają się niedawne, konkretne przykłady braków lub niejasnej odpowiedzialności — nie tylko deklarowane zainteresowanie.
- Organizator potrafi wskazać powtarzalny przepływ, który teraz odtwarza ręcznie.
- Uczestnicy pilota samodzielnie aktualizują przypisane pozycje, bez stałego ponaglania organizatora.
- Co najmniej jeden organizator płaci lub wpłaca uzgodnioną przedpłatę za kolejny pilot.

Jeśli brak tych sygnałów, **NO-GO dla budowy SaaS w tym segmencie**: zmienić ICP lub zakończyć projekt. Kryteria to bramki eksperymentu, nie statystyczny dowód rynku.

## [RISKS]

- GO wynika z możliwości taniego sprawdzenia hipotezy, a nie z potwierdzonego popytu.
- Bez wąskiego segmentu produkt pozostaje łatwym do skopiowania dodatkiem do istniejącej aplikacji.
- Rozmowy B2B mogą ujawnić, że prawdziwym problemem jest magazyn/inwentaryzacja, a nie lista na wyjazd — to zmieni zakres.
- Zainteresowanie pilota bez płatności może być fałszywie dodatnim sygnałem.

**Następny krok:** wykonać analizę ICP/JTBD i wybrać segment na podstawie dostępności realnych respondentów.

**Kluczowe pytanie:** Czy możesz dotrzeć do operatorów, którzy organizują kilka wyjazdów grupowych w roku i pozwolą przetestować listę podczas rzeczywistego wyjazdu?
