# Tworzenie własnych poziomów
Na tej stronie możesz się nauczyć tworzenia własnych poziomów.
## Drzewo plików
Aby dodać własne poziomy, należy stworzyć folder o dowolnej nazwie w **_Folder gry_/resources/app/src/js/jlevels/**, a w nim 5 plików .json.
Cztery z nich mogą mieć dowolną lecz unikalną, niepowtarzalną nazwę, będą one plikami z danymi mapy, lecz piąty musi mieć nazwę **order.json**.

## Pliki danych mapy
Pliki te muszą mieć rozszerzenie .json, oraz posiadać w sobie następujące klucze:
* "levelName": _string_ - ustala nazwę poziomu,
* "maxShots": _number_ - ustala ilość maksymalnych strzałów,
* "terrainRect": _array_ - lista prostokątnych części terenu, lista ta posiada zagnieżdżonymi listami z dowolną ilością liczb z 4 liczbami wymaganymi liczbami: pozycja x, pozycja y, szerokość, wysokość, oraz piąty dodatkową wartość - obrót,
* "terrainCircle": _array_ - podobnie jak terrainRect, jest to lista z zagnieżdżonymi listami, które posiadają 3 wymagane wartości: pozycja x, pozycja y oraz promień,
* "player": _array_ - lista ustalająca pozycje gracza, składa się z 3 wartości: pozycja x, pozycja y, wielkość _(UWAGA domyślna wielkość to 5)_
* "targets": _array_ - lista ustalająca cele do strzelania, zawierająca dowolną ilością zagnieżdżonych list które posiadają 4 wymagane wartości: pozycja x, pozycja y, promień, ilość punktów,
* "background" _array_ - lista z pięcioma wartościami ustalających tło: ścieżka do pliku, pozycja x, pozycja y, szerokość, wysokość.

### hidden.json
Plik nazwany hidden.json sprawi że poziom ten nie będzie się wyświetlał w menu głównym, przez co nie trzeba go wypełniać. Możliwe jest stworzenie również plików o nazwach hidden2.json, hidden3.json, hidden4.json aby nie wyświetlać więcej poziomów na danej stronie

## Plik order.json
Plik ten wymaga jeden klucz:
* "order": _array_ - lista ta ustala kolejność wyświetlania się poziomów na danej stronie. Można ustalać wartości od 0 do 3.

## Dodawanie grafik
Do gry trzeba dodać grafikę miniatury poziomu oraz można stworzyć własne tło
### Miniatura poziomu
Miniatura poziomu to grafika o wymiarach 175x120 oraz konkretną nazwę, jest to nazwa pliku poziomu lecz zamiast rozszerzenia .json rozszerzenie .png. Miniatura ta musi znjadować się w folderze **_Folder gry_/resources/app/src/assets/LevelImages**
### Własne tło
Własne tło można dodać do dowolnej ścieżki w folderze **_Folder gry_/resources/app/src/**, nie ma on żadnych wymagań co do wymiarów, wszystkie te rzeczy ustawia się w pliku z danymi gry.

# Przykładowy plik poziomu gry
Oto plik pierwszego poziomu o nazwie **tutorialLevel.json** w folderze **page1**:
```json
{
  "levelName": "Samouczek",
  "maxShots": 5,
  "terrainRect": [[400, 575, 800, 50]],
  "terrainCircle": [],
  "player": [400, 535, 5],
  "targets": [
    [100, 350, 45, 50],
    [200, 200, 45, 50],
    [400, 125, 45, 50],
    [600, 200, 45, 50],
    [700, 350, 45, 50]
  ],
  "background": ["assets/Backgrounds/map3.png", 0, 0, 1200, 659]
}

```