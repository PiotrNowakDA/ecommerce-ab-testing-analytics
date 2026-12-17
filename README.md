# A/B Testing Analytics Tool (Python + Tableau)

Kompleksowe narzędzie do analizy i wizualizacji testów A/B w e-commerce, łączące zautomatyzowane obliczenia statystyczne w **Pythonie (Google Colab)** z interaktywnym dashboardem w **Tableau Public**. Obydwa elementy tworzą jeden spójny projekt.

Rozwiązanie pozwala ocenić wyniki **4 równoległych eksperymentów** zarówno globalnie, jak i w pogłębionych przekrojach (`country`, `device`, `continent`, `channel`), z wbudowaną walidacją statystyczną na poziomie istotności $\alpha = 0{,}05$.

* **Interaktywny dashboard:** [Zobacz w Tableau Public](https://public.tableau.com/app/profile/piotr.nowak8276/viz/CreateYourABTestingTool_17960856839320/ABTEST?publish=yes)
* **Wynikowy plik CSV (Etap 1):** [Pobierz z Google Drive](https://drive.google.com/file/d/17j6EGjMg8eta0sHI6J5hn01cJmxxDHmd/view?usp=sharing)

---

## Kluczowe wnioski biznesowe (Test 1–4)

* **Test 1 - rekomendowany do wdrożenia:** statystycznie istotny wzrost w 3 z 4 badanych wskaźników lejka zakupowego:
  * `add_payment_info / session`: **+12,54%** ($p < 0{,}001$)
  * `begin_checkout / session`: **+6,66%** ($p = 0{,}003$)
  * `add_shipping_info / session`: **+6,56%** ($p = 0{,}009$)
  * `new_accounts / session`: **-3,35%** ($p = 0{,}123$ - zmiana nieistotna statystycznie)
* **Test 2 - brak istotnego efektu:** żadna z 4 metryk nie osiągnęła istotności statystycznej (wszystkie $p > 0{,}21$). Obserwowane wahania mieszczą się w granicach błędu losowego.
* **Test 3 - do odrzucenia:** brak istotnej poprawy w `add_payment_info / session` (**+1,47%**, $p = 0{,}520$) przy jednoczesnym istotnym spadku rozpoczęcia procesu zakupowego `begin_checkout / session` (**-3,35%**, $p = 0{,}012$).
* **Test 4 - do odrzucenia:** statystycznie istotne spadki w dwóch wskaźnikach: `begin_checkout / session` (**-2,35%**, $p = 0{,}046$) oraz `new_accounts / session` (**-3,36%**, $p = 0{,}018$). Pozostałe dwie metryki również wykazały nieistotne spadki.

---

## Podsumowanie wyników ogólnych (Test 1–4)

| Test | Metryka | Grupa 1 (kontrolna) | Grupa 2 (testowa) | Zmiana wzgl. | Z-stat | p-value | Istotna? ($\alpha=0{,}05$) |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | `add_payment_info / session` | 4,38% (`1 988 / 45 362`) | 4,93% (`2 229 / 45 193`) | **+12,54%** | `3,925` | `< 0,001` | Tak (wzrost) |
| **1** | `add_shipping_info / session` | 6,69% (`3 034 / 45 362`) | 7,13% (`3 221 / 45 193`) | **+6,56%** | `2,604` | `0,009` | Tak (wzrost) |
| **1** | `begin_checkout / session` | 8,34% (`3 784 / 45 362`) | 8,90% (`4 021 / 45 193`) | **+6,66%** | `2,979` | `0,003` | Tak (wzrost) |
| **1** | `new_accounts / session` | 8,43% (`3 823 / 45 362`) | 8,15% (`3 681 / 45 193`) | `-3,35%` | `-1,543` | `0,123` | Nie |
| **2** | `add_payment_info / session` | 4,63% (`2 344 / 50 637`) | 4,79% (`2 409 / 50 244`) | `+3,58%` | `1,241` | `0,215` | Nie |
| **2** | `add_shipping_info / session` | 6,87% (`3 480 / 50 637`) | 6,99% (`3 510 / 50 244`) | `+1,65%` | `0,710` | `0,478` | Nie |
| **2** | `begin_checkout / session` | 8,42% (`4 262 / 50 637`) | 8,58% (`4 313 / 50 244`) | `+1,99%` | `0,953` | `0,341` | Nie |
| **2** | `new_accounts / session` | 8,23% (`4 165 / 50 637`) | 8,33% (`4 184 / 50 244`) | `+1,24%` | `0,589` | `0,556` | Nie |
| **3** | `add_payment_info / session` | 5,17% (`3 623 / 70 047`) | 5,25% (`3 697 / 70 439`) | `+1,47%` | `0,643` | `0,520` | Nie |
| **3** | `add_shipping_info / session` | 7,56% (`5 298 / 70 047`) | 7,37% (`5 188 / 70 439`) | `-2,62%` | `-1,414` | `0,157` | Nie |
| **3** | `begin_checkout / session` | 13,61% (`9 532 / 70 047`) | 13,15% (`9 264 / 70 439`) | **-3,35%** | `-2,511` | `0,012` | Tak (spadek) |
| **3** | `new_accounts / session` | 8,36% (`5 856 / 70 047`) | 8,27% (`5 822 / 70 439`) | `-1,13%` | `-0,643` | `0,520` | Nie |
| **4** | `add_payment_info / session` | 3,55% (`3 731 / 105 079`) | 3,42% (`3 601 / 105 141`) | `-3,54%` | `-1,571` | `0,116` | Nie |
| **4** | `add_shipping_info / session` | 4,88% (`5 128 / 105 079`) | 4,71% (`4 956 / 105 141`) | `-3,41%` | `-1,786` | `0,074` | Nie |
| **4** | `begin_checkout / session` | 11,95% (`12 555 / 105 079`) | 11,67% (`12 267 / 105 141`) | **-2,35%** | `-1,996` | `0,046` | Tak (spadek) |
| **4** | `new_accounts / session` | 8,55% (`8 984 / 105 079`) | 8,26% (`8 687 / 105 141`) | **-3,36%** | `-2,375` | `0,018` | Tak (spadek) |

### Wyniki w segmentach (`ab_test_results_all_segments.csv`)

Wygenerowany plik zbiorczy zawiera **1 968 wierszy** (poziom ogólny oraz wszystkie podziały wymiarowe). Liczba kombinacji wykazujących istotność statystyczną ($p < 0{,}05$):
* **Country (`country`):** `293` segmenty
* **Channel (`channel`):** `32` segmenty
* **Continent (`continent`):** `28` segmentów
* **Device (`device`):** `17` segmentów

---

## Interaktywny dashboard (Tableau Public)

**[Otwórz interaktywny dashboard w Tableau Public](https://public.tableau.com/app/profile/piotr.nowak8276/viz/CreateYourABTestingTool_17960856839320/ABTEST?publish=yes)**

Dashboard umożliwia interaktywny wybór numeru testu (`1`–`4` lub `(All)`) oraz filtrowanie według **zakresu dat** (`11/1/2020` – `1/27/2021`), **kanału ruchu**, **kontynentu**, **kraju** i **urządzenia**. Na widok składają się:
* **Kontrola podziału próby (SRM / balans grup):** wykres kołowy `Groups` (dla Testu 4 idealny podział 50% / 50%) oraz skumulowane wykresy porównujące strukturę ruchu grup 1 i 2 według urządzeń (`Devices`), kontynentów (`Continents`), krajów (`Countries`) i kanałów (`Channels`).
* **Zestawienie zdarzeń:** tabele `value` (wolumeny wszystkich 14 zdarzeń od `page_view` i `session` po `add_payment_info` i `session with orders`) oraz `value (%)` (różnice procentowe między grupami).
* **Moduł istotności statystycznej:** opis metodologii, tabela `Significance Table` (współczynniki konwersji, zmiana względna, `p-value`, `Z-stat`) oraz poziomy wykres `Significance Chart` z 3-kolorowym oznaczeniem istotności (zielony - istotny wzrost, czerwony - istotny spadek, szary - brak istotności).

---

## Metodologia i architektura rozwiązania

1. **Etap 1 - Obliczenia statystyczne (Python / Google Colab):**
   * Wczytanie surowych danych zdarzeń (`date`, `country`, `device`, `continent`, `channel`, `test`, `test_group`, `event_name`, `value`).
   * Zdefiniowanie tabeli konfiguracyjnej badanych metryk (`metrics_config`: `add_payment_info / session`, `add_shipping_info / session`, `begin_checkout / session`, `new_accounts / session`) - bez sztywnego kodowania liczby wskaźników w logice obliczeniowej.
   * Uniwersalna funkcja `calculate_ab_significance(df, metrics_table, group_cols, alpha=0.05)` buduje tabelę przestawną (`pivot_table`) dla grup `1` (kontrolna) i `2` (testowa), iteruje po segmentach i metrykach, zabezpiecza przypadki brzegowe (np. dzielenie przez zero) i wylicza dwustronny **test Z dla dwóch proporcji** (`statsmodels.stats.proportion.proportions_ztest`, poziom ufności 95%).
   * Eksport dwóch gotowych plików CSV: `ab_test_results_overall.csv` (wyniki ogólne) oraz `ab_test_results_all_segments.csv` (wyniki dla wszystkich wymiarów).

2. **Etap 2 - Wizualizacja (Tableau Public):**
   * Połączenie wyników CSV z dashboardem `AB TEST` po kluczach `test` i `test_number`.
   * Zbudowanie tabeli `Significance Table` i wykresu `Significance Chart` sterowanych wspólnym filtrem testu.

---

## Narzędzia i technologie

* **Analiza i statystyka:** Python (`pandas`, `numpy`, `statsmodels`), Google Colab
* **Wizualizacja i BI:** Tableau Public

---

## Struktura repozytorium

* `notebook/Portfolio_Project_2.ipynb` - kompletny notatnik z agregacją danych, uniwersalną funkcją testu Z oraz tabelami wyników (ogólnych i segmentowych)
