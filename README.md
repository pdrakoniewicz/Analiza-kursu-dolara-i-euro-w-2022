# Analiza kursu dolara i euro w 2022 roku (Excel)

Prosta analiza statystyczna dziennych kursów USD i EUR w 2022 roku przygotowana w Microsoft Excel. Celem było porównanie zmienności obu walut w ciągu roku, sprawdzenie zależności między ich kursami oraz wyznaczenie prostej prognozy liniowej na styczeń 2023.

## Dane

Zbiór obejmuje 252 notowania dzienne (dni robocze) z okresu od 3 stycznia 2022 do 30 grudnia 2022 roku dla kursów 1 USD oraz 1 EUR wyrażonych w PLN. Dane pochodzą z archiwum średnich kursów walut Narodowego Banku Polskiego (NBP, Tabela A).

## Co znajduje się w skoroszycie

- `dane` - surowe dane z dziennymi kursami USD i EUR
- `podstawowe obliczenia` - statystyki opisowe dla obu walut (średnia, minimum, maksimum, odchylenie standardowe, współczynnik zmienności, moda, kwartyle, rozstęp, IQR, skośność)
- `wykresy` - wykresy rozkładu (histogramy) oraz wykresy pudełkowe (box plot) dla kursu dolara i euro
- `korelacja` - macierz korelacji, współczynnik determinacji i zbieżności, wykresy rozrzutu, wyznaczone równania regresji liniowej oraz prognoza na styczeń 2023

## Główne wnioski

- Dolar był w 2022 roku wyraźnie bardziej zmienny niż euro - odchylenie standardowe wyniosło 0,278 zł (współczynnik zmienności 6,23%) przy rozstępie 1,12 zł (min. 3,92 zł w lutym, max. 5,04 zł we wrześniu).
- Kurs euro był znacznie stabilniejszy - średnia wyniosła 4,69 zł, odchylenie standardowe 0,088 zł (zmienność 1,87%), a kurs wahał się od 4,49 zł w lutym do 4,96 zł na początku marca.
- Między kursem dolara a kursem euro występuje silna dodatnia korelacja na poziomie 0,85 (współczynnik determinacji R^2 = 0,73).
- Trend liniowy dla kursu USD w czasie jest wyraźniejszy (korelacja z datą 0,74) niż dla EUR (0,52). Na podstawie prostej regresji liniowej oszacowano orientacyjną prognozę na styczeń 2023 (ok. 4,82-4,88 zł dla USD oraz 4,78-4,80 zł dla EUR).

## Plik i uruchomienie

Cała analiza, formuły i wykresy znajdują się w pliku `Analiza zmian kursu dolara i euro.xlsx`. Wystarczy pobrać plik i otworzyć go w programie Microsoft Excel.
