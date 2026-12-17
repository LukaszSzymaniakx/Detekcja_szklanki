# Detekcja szklanki + ocena: pełna / pusta

Zadanie #3 – Rozpoznawanie obrazu (Google Colab). Notebook: `Detekcja_szklanki.ipynb`.

## Cel
Wykryć szklankę na zdjęciu i ocenić, czy jest pełna, czy pusta.

## Dane
19 własnych zdjęć (8 pustych, 11 pełnych): dwie szklanki, woda (5 zdjęć) i czerwony napój (6 zdjęć), światło dzienne, jasny blat, ujęcia z boku i z góry.

## Metoda
1. **Preprocessing:** filtr bilateralny, CLAHE, korekcja gamma, wyostrzenie.
2. **Detekcja:** gotowy YOLOv8n (COCO). COCO nie ma klasy "glass", więc jako szklankę biorę `cup`, `wine glass` i `vase`.
3. **Ocena:** różnica koloru (Lab) między środkiem szklanki a tłem wokół niej. Jeśli `dE > 45`, szklanka jest pełna.

## Wyniki
| podejście | dokładność |
|---|---|
| nasycenie HSV, próg 25, bez `vase` | 9/19 = 47,4% |
| różnica koloru względem tła, z `vase` (finalne) | **14/19 = 73,7%** |

Macierz pomyłek (finalna):

| prawda \ predykcja | PUSTA | PELNA | BRAK |
|---|---|---|---|
| PUSTA | 8 | 0 | 0 |
| PELNA | 5 | 6 | 0 |

## Wnioski i ograniczenia
- Puste szklanki i kolorowy napój rozpoznane poprawnie; wszystkie 5 pomyłek to woda.
- Bezbarwna ciecz nie zmienia koloru, więc metoda oparta na kolorze jej nie rozpozna. Do wody potrzebny byłby własny wytrenowany model.
- Pierwsza wersja mierzyła kolor tła widocznego przez szkło, nie cieczy, dlatego wypadła gorzej niż zgadywanie.
- Klasa `vase` była potrzebna: COCO tak często nazywa szklanki bez nóżki.
- Próg 45 dobrano na tych samych 19 zdjęciach, więc wynik jest zawyżony. Zbiór jest mały i mało zróżnicowany (jedno tło, dwie szklanki).
