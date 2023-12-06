## Import `wx, mysql.connector`

Na początku omówimy wymagane paczki do instalacji:
```python
import wx
import wx.grid
import mysql.connector
```
Biblioteka 'wxPython' to zestaw narzędzi do tworzenia graficznych interfejsów użytkownika (GUI) w języku Python. Pozwala na tworzenie aplikacji z interfejsem graficznym, co umożliwia użytkownikom korzystanie z programu za pomocą klikania, przeciągania i upuszczania, a nie tylko wprowadzania komend w wierszu poleceń.

Paczka 'mysql.connector' jest używana w języku Python do obsługi połączeń z bazą danych MySQL.

Dni tygodnia zostały zdefiniowane jako stała lista 'days_of_week' w celu jednokrotnej deklaracji i użycia w różnych miejscach kodu.

```python
days_of_week = ["Poniedziałek", "Wtorek", "Środa", "Czwartek", "Piątek", "Sobota", "Niedziela"]
```
 Ta lista jest później używana do różnych celów, takich jak tworzenie nagłówków kolumn w tabelach czy przypisywanie dniom tygodnia odpowiednich wartości.

## Klasa `JMFIT`

'class JMFIT(wx.Frame):' Zaczyna definicję nowej klasy o nazwie JMFIT, która dziedziczy po klasie 'wx.Frame'. To oznacza, że 'JMFIT' jest podklasą klasy 'wx.Frame', co umożliwia korzystanie z funkcji i cech okna ramki dostarczanych przez bibliotekę 'wxPython'.

```python
class JMFIT(wx.Frame):
```

Dzięki dziedziczeniu, obiekt klasy 'JMFIT' może korzystać z wszystkich funkcji, które udostępnia 'wx.Frame', co ułatwia tworzenie niestandardowych okien i dostosowywanie ich do potrzeb aplikacji.

### Metoda `__init__`

Metoda inicjalizacja, wywoływana przy tworzeniu obiektu klasy. Ustawia podstawowe właściwości okna, takie jak okno nadrzędne, tytuł oraz rozmiar.

```python
def __init__(self, parent, title):
    super(JMFIT, self).__init__(parent, title=title, size=(1200, 600))
```

`super(JMFIT, self)` odnosi się do klasy nadrzędnej 'wx.Frame' dla klasy 'JMFIT'.

`__init__(parent, title=title, size=(1200, 600))` wywołuje konstruktor klasy 'wx.Frame' z określonymi parametrami:
   'parent:' Okno nadrzędne, w którym nowe okno będzie utworzone.
   'title:' Tytuł nowego okna.
   'size:' Rozmiar nowego okna.

```python
        self.panel = wx.Panel(self)
        self.init_ui()
        self.daily_nutrition_totals = {day: [0, 0, 0, 0] for day in days_of_week}
```
`self.panel:` Tworzy obiekt panelu `wx.Panel`, który będzie używany jako pojemnik dla elementów interfejsu użytkownika. Panel jest jednym z elementów składających się na okno główne.

`self.init_ui():` Metoda `init_ui()` inicjuje interfejs użytkownika. 

### Inicjalizacja Interfejsu Użytkownika `(init_ui)`

```python
    def init_ui(self):
        sizer = wx.BoxSizer(wx.VERTICAL)
```
`def init_ui(self):` Jest to metoda, która zajmuje się inicjalizacją interfejsu użytkownika.

`sizer = wx.BoxSizer(wx.VERTICAL):` Tworzy obiekt 'wx.BoxSizer' zorientowany wertykalnie 'Zorientowany wertykalnie oznacza, że elementy są rozmieszczane w kierunku pionowym, czyli jeden pod drugim. '(wx.VERTICAL). Sizer' (układ graficzny) jest używany do zarządzania rozmieszczeniem i rozmiarami elementów interfejsu. W tym przypadku, ustawienie 'wx.VERTICAL' oznacza, że elementy będą rozmieszczane pionowo.

Ta linia kodu przygotowuje obiekt `sizer`, który będzie odpowiedzialny za rozmieszczenie elementów interfejsu w układzie pionowym. Następnie ten 'sizer' będzie dodawany do panelu, co pozwoli na prawidłowe rozmieszczenie elementów w oknie głównym aplikacji.

### Tworzenie tabeli meal_table

```python
self.meal_table = wx.grid.Grid(self.panel)
``` 
tworzy obiekt tabeli `Grid` do wyświetlania danych na panelu interfejsu użytkownika 

`wx.grid.Grid:` Jest to klasa z biblioteki 'wxPython', która reprezentuje tabelę w interfejsie użytkownika. Tabela ta jest dostosowana do wyświetlania danych w formie siatki, gdzie każda komórka tabeli może przechowywać dane tekstowe lub inne elementy.

`self.meal_table:` Jest to atrybut (zmienna) obiektu, który przechowuje tabelę. Użycie 'self' oznacza, że jest to atrybut dostępny dla całej klasy (jest to zazwyczaj używane w kontekście klas).

`wx.grid.Grid(self.panel):` Tworzy nowy obiekt tabeli, a 'self.panel' wskazuje, że tabela będzie umieszczona na panelu 'self.panel'. Panel stanowi kontener, na którym umieszczane są różne elementy interfejsu użytkownika.

W skrócie, ta linia kodu tworzy tabelę, która będzie używana do wyświetlania danych, a ta tabela będzie umieszczona na panelu interfejsu użytkownika 'self.panel'

```python
 self.meal_table.CreateGrid(4 * 2, 8)
```

`CreateGrid:` Jest to metoda obiektu klasy 'wx.grid.Grid', służąca do stworzenia siatki, czyli tabeli, która będzie używana do wyświetlania danych.

`(4 * 2, 8):` To argumenty przekazywane do metody 'CreateGrid'. Pierwszy argument (4 * 2) określa liczbę wierszy w tabeli, a drugi argument (8) określa liczbę kolumn. W tym przypadku tabela ma 8 kolumn i 8 wierszy (4 * 2), co oznacza, że jest podzielona na 4 sekcje, a każda sekcja ma 2 wiersze.

W rezultacie ta linia kodu tworzy tabelę o rozmiarze 8x8, gdzie każda sekcja ma 2 wiersze.

```python
        for row in range(self.meal_table.GetNumberRows()):
            self.meal_table.AutoSizeRow(row)
```

Dla każdego wiersza w tabeli 'self.meal_table' wykonuje się funkcja 'AutoSizeRow(row)'. Wywołanie tej funkcji oznacza, że wysokość wiersza (row) jest dostosowywana automatycznie do jego zawartości.

Działa to tak, że dla każdego wiersza, funkcja sprawdza zawartość komórek w danym wierszu i ustawia wysokość wiersza tak, aby cała zawartość była widoczna, bez konieczności przewijania. Jeśli zawartość w danym wierszu jest dłuższa niż domyślna wysokość wiersza, to po wywołaniu `AutoSizeRow(row)`, wiersz zostanie dostosowany, aby cała treść była widoczna.

```python
        days_of_week = ["Poniedziałek", "Wtorek", "Środa", "Czwartek", "Piątek", "Sobota", "Niedziela", "komentarz"]
        renderer = wx.grid.GridCellAutoWrapStringRenderer()
        self.meal_table.SetDefaultRenderer(renderer)
```

Ten fragment kodu przygotowuje środowisko tabeli `self.meal_table`, definiuje listę dni tygodnia `days_of_week`, a także ustawia render tekstowy, który pozwala na automatyczne zawijanie tekstu w komórkach tabeli.

```python
        for col in range(self.meal_table.GetNumberCols()):
            self.meal_table.SetColSize(col, 140)
```
for col - oznacza iterację przez wszystkie kolumny w tabeli posiłków (self.meal_table).

`SetColSize(col, 140)` ustawia szerokość każdej kolumny na 140 pikseli. Jest to ustawienie szerokości kolumn tabeli posiłków. Każda kolumna będzie miała tę samą szerokość, ustaloną na 140 pikseli. Działa to jako forma ustalania stałej szerokości kolumn tabeli.

```python
        for row in range(self.meal_table.GetNumberRows()):
            self.meal_table.SetRowSize(row, 40)
```

`for row in range` oznacza iterację przez wszystkie wiersze w tabeli posiłków 'self.meal_table'.

`SetRowSize(row, 40)` ustawia wysokość każdego wiersza na 40 pikseli. Jest to ustawienie wysokości wierszy tabeli posiłków. Każdy wiersz będzie miał tę samą wysokość, ustaloną na 40 pikseli. Działa to jako forma ustalania stałej wysokości wierszy tabeli.

```python
        for col, day in enumerate(days_of_week):
            self.meal_table.SetColLabelValue(col, day)
```

`for col:` oznacza iterację przez dni tygodnia przechowywane w liście 'days_of_week'. 'enumerate' służy do jednoczesnego pobierania indeksu (numeru dnia) i samego dnia z listy.

`SetColLabelValue(col, day)` ustawia etykiety kolumn tabeli posiłków. Każda kolumna reprezentuje jeden dzień tygodnia, a etykieta tej kolumny to nazwa odpowiadającego dnia. W tym przypadku, etykiety kolumn są ustawiane na nazwy dni tygodnia.

```python
        meals = ["Śniadanie", "II Śniadanie", "Obiad", "Kolacja"]
        combo_boxes = []
```

`meals = ["Śniadanie", "II Śniadanie", "Obiad", "Kolacja"]` to lista posiłków, które są używane jako nazwy posiłków w tabeli.

`combo_boxes = []` to pusta lista, która będzie przechowywała obiekty 'wx.ComboBox'. Te obiekty są tworzone dla każdego wiersza w tabeli, a później będą używane do wyboru posiłku z rozwijanej listy 'ComboBox'.

```python
        meal_background_colors = {
            "Śniadanie": wx.Colour(144, 238, 144),  
            "II Śniadanie": wx.Colour(144, 238, 144), 
            "Obiad": wx.Colour(144, 238, 144),  
            "Kolacja": wx.Colour(144, 238, 144), 
}
```

`meal_background_colors` to słownik, który przypisuje kolor tła dla każdego z posiłków. Każdy klucz w słowniku odpowiada jednemu z posiłków, a wartość to kolor tła, który zostanie użyty w danej komórce tabeli dla danego posiłku. W tym przypadku, dla wszystkich posiłków ("Śniadanie", "II Śniadanie", "Obiad", "Kolacja") został przypisany jasnozielony kolor tła

```python
        for row, meal in enumerate(meals):
            for col in range(7):
                self.meal_table.SetCellValue(row * 2, col, meal)
```

pętla `for row, meal in enumerate(meals):` iteruje po liście meals, która zawiera nazwy posiłków. W każdej iteracji tej pętli, następuje druga pętla for col in range(7):, która iteruje po kolumnach tabeli (od poniedziałku do niedzieli). W każdej komórce tabeli ustawiana jest nazwa posiłku 'meal' w odpowiednim wierszu i kolumnie.Dla każdego posiłku, jego nazwa zostaje ustawiona w dwóch kolejnych wierszach (bo dla jednego posiłku mamy dwie kolejne komórki w jednej kolumnie), stąd 'row * 2'. Zmienna col odpowiada dniom tygodnia (kolumnom tabeli).

```pyhon
                combo_box = wx.ComboBox(self.panel, choices=self.get_meals_from_database(), style=wx.CB_DROPDOWN)
                combo_boxes.append(combo_box)
                self.meal_table.SetCellEditor(row * 2 + 1, col, wx.grid.GridCellChoiceEditor(combo_box.GetItems()))
                self.meal_table.SetCellValue(row * 2 + 1, col, combo_box.GetValue())

        sizer.Add(self.meal_table, 1, flag=wx.EXPAND)
```
Ten fragment kodu jest odpowiedzialny za utworzenie i konfigurację ComboBoxów (rozwijanych list wyboru) w tabeli posiłków 'self.meal_table'. Rozwijane listy te służą do wyboru konkretnego posiłku z listy dostępnych dań. Poniżej krótki opis każdego kroku:

`combo_box = wx.ComboBox(self.panel, choices=self.get_meals_from_database(), style=wx.CB_DROPDOWN):` Tworzy nowy ComboBox, który jest umieszczony na panelu (self.panel). Wybór dostępnych dań (choices) pobierany jest z funkcji 'self.get_meals_from_database()', która wydaje się pobierać posiłki z bazy danych. Styl 'wx.CB_DROPDOWN' oznacza, że ComboBox będzie rozwijany.

`combo_boxes.append(combo_box):` Dodaje utworzony ComboBox do listy 'combo_boxes'. Może to być użyte później, jeśli istnieje potrzeba odwołania się do tych ComboBoxów.

`self.meal_table.SetCellEditor(row * 2 + 1, col, wx.grid.GridCellChoiceEditor(combo_box.GetItems())):` Ustawia edytor komórek w tabeli dla danej komórki, co oznacza, że ​​można będzie używać ComboBoxa w tej komórce.` wx.grid.GridCellChoiceEditor` jest używany jako edytor, a jego opcje `choices` są pobierane z utworzonego wcześniej ComboBoxa.

`self.meal_table.SetCellValue(row * 2 + 1, col, combo_box.GetValue()):` Ustawia początkową wartość dla danej komórki jako aktualną wartość ComboBoxa. To gwarantuje, że tabela posiłków ma początkowe wartości wybrane w ComboBoxach.

`sizer.Add(self.meal_table, 1, flag=wx.EXPAND):` Dodaje tabelę posiłków do sizer'a, który jest następnie używany do ustalenia układu elementów na panelu. flag=wx.EXPAND oznacza, że tabela ma być rozszerzana w miarę możliwości

### Tworzenie Tabeli macro_table

```python
        self.macro_table = wx.grid.Grid(self.panel)
        self.macro_table.CreateGrid(4, 8)
```

identyczna zasada jak przy tworzeniu 'meal_table'

```python
        for row, macro in enumerate(macros):
            for col in range(8):
                if col == 0:
                    self.macro_table.SetCellValue(row, col, macro)
                else:
                    self.macro_table.SetCellValue(row, col, "")  

        sizer.Add(self.macro_table, 1, flag=wx.EXPAND)
```

`for row, macro in enumerate(macros):` Pętla iteruje po elementach listy macros, gdzie każdy element to nazwa makro (np. "Białko", "Tłuszcze", "Węglowodany", "Kalorie"). enumerate jest używane do jednoczesnego uzyskiwania wartości i indeksu każdego elementu.

`for col in range(8):` Kolejna pętla iteruje po kolumnach tabeli (8 kolumn).

`if col == 0:` Warunek sprawdza, czy obecna kolumna to pierwsza kolumna (kolumna z nazwami makro). Jeśli tak, ustawia wartość komórki na nazwę makro.

`else:` Jeśli obecna kolumna to nie pierwsza, ustawia wartość komórki na pusty ciąg znaków (""). To może być użyte do początkowego wyczyszczenia wartości w komórkach, jeśli zachodzi taka potrzeba.

`self.macro_table.SetCellValue(row, col, macro):` Ustawia wartość komórki tabeli makro w zależności od warunków w poprzednich krokach.

`sizer.Add(self.macro_table, 1, flag=wx.EXPAND):` Dodaje tabelę makro do sizer'a, który jest używany do ustalenia układu elementów na panelu. 

`flag=wx.EXPAND` oznacza, że tabela ma być rozszerzana w miarę możliwości.

```python
        button = wx.Button(self.panel, label='Zapisz')
        button.Bind(wx.EVT_BUTTON, self.save_plan)
        sizer.Add(button, flag=wx.TOP | wx.BOTTOM, border=10)

        self.panel.SetSizer(sizer)
        self.Center()
        self.Show()
```

`button = wx.Button(self.panel, label='Zapisz'):` Tworzy przycisk o etykiecie 'Zapisz' i przypisuje go do zmiennej button. Przycisk jest utworzony w obrębie panelu (self.panel).

`button.Bind(wx.EVT_BUTTON, self.save_plan):` Przypisuje zdarzenie do przycisku. W tym przypadku, gdy przycisk zostanie naciśnięty (zdarzenie `wx.EVT_BUTTON)`, wywołuje się metoda self.save_plan.

`sizer.Add(button, flag=wx.TOP | wx.BOTTOM, border=10):` Dodaje przycisk do sizer'a, który jest używany do ustalania układu elementów na panelu.
 
`flag=wx.TOP | wx.BOTTOM` oznacza, że odstępy górny i dolny będą dodane wokół przycisku, a border=10 ustala wartość tych odstępów na 10 pikseli.

`self.panel.SetSizer(sizer):` Przypisuje sizer do panelu, co umożliwia mu zarządzanie układem elementów.

`self.Center():` Centruje ramkę na ekranie.

`self.Show():` Wyświetla ramkę, aby stała się widoczna dla użytkownika.

```python
        self.Bind(wx.grid.EVT_GRID_SELECT_CELL, self.on_cell_selected, self.meal_table)
```
odpowiada za przypisanie zdarzenia `wx.grid.EVT_GRID_SELECT_CELL` do metody self.on_cell_selected, która będzie wywołana, gdy użytkownik wybierze komórkę w tabeli posiłków (self.meal_table).

`self.Bind(wx.grid.EVT_GRID_SELECT_CELL`, self.on_cell_selected, self.meal_table): Metoda Bind jest używana do powiązania zdarzenia z odpowiednią funkcją obsługującą. W tym przypadku, kiedy użytkownik wybierze komórkę w tabeli posiłków, zostanie wywołana metoda self.on_cell_selected.

Zdarzenie to jest związane z obiektem `self.meal_table`, co oznacza, że odnosi się do tej konkretnej tabeli.

### Pobieranie posiłków z bazy danych MySQL

```python
    def get_meals_from_database(self):      
        db_config = {
            'host': 'localhost',
            'user': 'root',
            'password': 'TuPowinnoByćHasło',
            'database': 'Przepisy_PDI',
            'raise_on_warnings': True
        }

        meals = []
```

`db_config:` Zawiera dane do połączenia z bazą danych, takie jak host, użytkownik, hasło, nazwa bazy danych itp.

`meals = []:` Inicjalizuje pustą listę, która będzie przechowywać nazwy posiłków.

`try:` Otwiera blok try, w którym próbuje się połączyć z bazą danych i pobrać dane.

`connection = mysql.connector.connect(**db_config):` Nawiązuje połączenie z bazą danych na podstawie danych zawartych w db_config.

`cursor = connection.cursor():` Tworzy obiekt kursora, który umożliwia wykonywanie zapytań do bazy danych.

`cursor.execute('SELECT DISTINCT posiłek FROM Przepisy'):` Wykonuje zapytanie SQL, aby pobrać unikalne nazwy posiłków z tabeli Przepisy.

`meals = [meal[0] for meal in cursor.fetchall()]` Przetwarza wyniki zapytania i zapisuje unikalne nazwy posiłków do listy meals.

`except mysql.connector.Error as err:` W przypadku wystąpienia błędu, drukuje komunikat o błędzie.

`finally:` Blok finally jest zawsze wykonywany, niezależnie od tego, czy wystąpił błąd czy nie. W tym przypadku zamyka połączenie z bazą danych.

`return meals:` Zwraca listę unikalnych nazw posiłków pobranych z bazy danych.

```python
            cursor = connection.cursor()
            cursor.execute('SELECT DISTINCT posiłek FROM Przepisy')
            meals = [meal[0] for meal in cursor.fetchall()]
        except mysql.connector.Error as err:
            print(f"Error: {err}")
        finally:
            connection.close()

        return meals
```
`cursor = connection.cursor():` Tworzy obiekt kursora, który umożliwia wykonanie poleceń SQL w bazie danych.

`cursor.execute('SELECT DISTINCT posiłek FROM Przepisy'):` Wykonuje zapytanie SQL, które pobiera unikalne nazwy posiłków z tabeli Przepisy.

`meals = [meal[0] for meal in cursor.fetchall()]:` Przetwarza wyniki zapytania, pobierając jedną nazwę  posiłku z każdego rekordu i zapisując je w liście meals. Używa się list comprehension, aby zwięźle utworzyć listę na podstawie wyników.

`except mysql.connector.Error as err:` W przypadku wystąpienia błędu połączenia z bazą danych, drukuje informacje o błędzie.

`finally:` Blok finally jest zawsze wykonywany, niezależnie od tego, czy wystąpił błąd czy nie. Zamyka połączenie z bazą danych w celu zwolnienia zasobów.

`return meals:` Zwraca listę unikalnych nazw posiłków pobranych z bazy danych.

```python
    def on_cell_selected(self, event):
        selected_row = event.GetRow()
        selected_col = event.GetCol()
```

W tej funkcji obsługującej zdarzenie wyboru komórki w tabeli posiłków (meal_table), następuje pobranie indeksu wybranej komórki (wiersza i kolumny).

`selected_row = event.GetRow(): `Pobiera indeks wiersza wybranej komórki zdarzenia.

`selected_col = event.GetCol():` Pobiera indeks kolumny wybranej komórki zdarzenia.

Te dwa kroki pozwalają na uzyskanie informacji o konkretnej komórce, na którą użytkownik kliknął w tabeli posiłków. Następnie w funkcji możesz wykorzystać te informacje do dalszej obsługi zdarzenia, na przykład do uzyskania wartości komórki czy wykonania innych operacji związanych z wyborem konkretnej komórki w tabeli

```python
        if selected_row % 2 == 0:
            selected_meal = self.meal_table.GetCellValue(selected_row, selected_col)
            combo_box_value = self.meal_table.GetCellValue(selected_row + 1, selected_col)
```

Warunek `if selected_row % 2 == 0:` sprawdza, czy wybrany został wiersz o parzystym indeksie (numerze). W kontekście kodu, zakłada się, że wiersze o parzystych indeksach zawierają nazwy posiłków, a wiersze o indeksach nieparzystych zawierają ComboBoxy z wyborem konkretnego posiłku.

`selected_meal = self.meal_table.GetCellValue(selected_row, selected_col):` Pobiera wartość komórki o wybranym wierszu i kolumnie, co oznacza nazwę danego posiłku.

`combo_box_value = self.meal_table.GetCellValue(selected_row + 1, selected_col):` Pobiera wartość ComboBoxa znajdującego się pod wybranym wierszem, co oznacza wybrany posiłek dla danego dnia tygodnia.

Obydwa te kroki są wykonane jedynie w przypadku, gdy użytkownik wybierze wiersz o parzystym indeksie, co odpowiada wierszom z nazwami posiłków. W przypadku wierszy o indeksach nieparzystych (ComboBoxy), te kroki są pomijane, ponieważ informacje o posiłkach dla danego dnia tygodnia są już dostępne w ComboBoxach i nie trzeba ich ponownie pobierać z tabeli.

```python
            self.update_macro_table(selected_col + 1, selected_meal, combo_box_value)
```

Ta linia kodu wywołuje funkcję `update_macro_table`, przekazując jej trzy argumenty:

`selected_col + 1`: Numer kolumny, który jest przesunięty o 1, ponieważ kolumna 0 w tabeli makr odpowiada nagłówkom dni tygodnia, a kolumny 1 i dalej zawierają wartości odżywcze dla danego posiłku.

`selected_meal`: Nazwa wybranego posiłku, którą wcześniej pobrano z wiersza z nazwami posiłków.

`combo_box_value`: Wybrany posiłek z ComboBoxa, który znajduje się w wierszu poniżej nazwy posiłku.

Funkcja `update_macro_table` jest odpowiedzialna za pobranie z bazy danych wartości odżywczych dla wybranego posiłku (`combo_box_value`) i zaktualizowanie komórek w tabeli makr. W rezultacie tabela makr zostanie zaktualizowana o wartości odżywcze dla danego posiłku w danym dniu tygodnia.

### Aktualizacja tabeli makr

```python
   def update_macro_table(self, col_index, selected_meal, combo_box_value):
        db_config = {
            'host': 'localhost',
            'user': 'root',
            'password': 'TuHasło',
            'database': 'Przepisy_PDI',
            'raise_on_warnings': True
        }

        connection = None

        try:
            connection = mysql.connector.connect(**db_config)
            cursor = connection.cursor()

```

funkcja `update_macro_table` zajmuje się aktualizacją tabeli makr na podstawie wybranego posiłku. Korzysta z połączenia z bazą danych, które wcześniej nawiązano, aby pobrać wartości odżywcze dla tego posiłku. Jeśli połączenie jest udane, funkcja przegląda dane odżywcze dla wybranego posiłku z bazy danych i aktualizuje odpowiednie komórki w tabeli makr. W przypadku wystąpienia błędu, funkcja obsługuje go, a następnie zamyka połączenie z bazą danych.

```python
            nutrition_query = f"SELECT wartosci_odzywcze_bialko, wartosci_odzywcze_tluszcze, " \
                              f"wartosci_odzywcze_weglowodany, wartosci_odzywcze_kalorie " \
                              f"FROM Przepisy WHERE posiłek = %s"

            cursor.execute(nutrition_query, (combo_box_value,))

            nutrition_values = cursor.fetchone()
            print(f"Wybrany posiłek: {selected_meal}")
            print(f"Wartośći odżywcze: {nutrition_values}")
```

zapytanie SQL (nutrition_query) jest dynamicznie tworzone na podstawie wybranego posiłku. Następnie wykonuje się to zapytanie, z parametrem przekazującym wartość wybranego posiłku, aby uzyskać wartości odżywcze z bazy danych. Otrzymane wartości są następnie wypisywane na konsoli w celu sprawdzenia poprawności działania.

```python
            for row, nutrition_value in enumerate(nutrition_values):
                self.macro_table.SetCellValue(row, col_index, str(nutrition_value))
```
dla każdej wartości odżywczej uzyskanej z bazy danych, aktualizowane są odpowiednie komórki w tabeli makro (self.macro_table). Wartości te są umieszczane w wierszach odpowiadających danym makroelementom (Białko, Tłuszcze, Węglowodany, Kalorie) oraz kolumnie, która reprezentuje konkretny dzień tygodnia. Działa to w sposób iteracyjny, przypisując wartości odżywcze do odpowiednich miejsc w tabeli.

```python
                day_of_week = self.macro_table.GetColLabelValue(col_index)
                self.daily_nutrition_totals[day_of_week][row] += float(nutrition_value)
```

W tym fragmencie kodu dodawane są wartości odżywcze wybranego posiłku do sumy dla danego dnia tygodnia. Zmienna self.daily_nutrition_totals jest słownikiem, gdzie klucze to nazwy dni tygodnia, a wartości to listy sumy wartości odżywczych dla poszczególnych makroelementów (Białko, Tłuszcze, Węglowodany, Kalorie). Dzięki temu, dla każdego dnia tygodnia i każdego makroelementu, suma jest aktualizowana o wartość odżywczą wybranego posiłku.

```python
            for col, day in enumerate(self.daily_nutrition_totals.keys()):
                for row, total_value in enumerate(self.daily_nutrition_totals[day]):
                    self.macro_table.SetCellValue(row, col + 1, str(total_value))

        except mysql.connector.Error as err:
            print(f"Error: {err}")
        finally:
            if connection:
                connection.close()
```

Definicja metody `update_macro_table:`

Metoda ta przyjmuje trzy argumenty: `col_index` (indeks kolumny), selected_meal (wybrany posiłek) i combo_box_value (wartość z ComboBoxa).

Tworzy połączenie z bazą danych na podstawie konfiguracji.

Zapytanie do bazy danych:
Buduje zapytanie SQL, które wybiera wartości odżywcze (wartosci_odzywcze_bialko, wartosci_odzywcze_tluszcze, wartosci_odzywcze_weglowodany, wartosci_odzywcze_kalorie) dla danego posiłku z tabeli Przepisy.

Pobieranie wartości odżywczych:

Wykonuje zapytanie do bazy danych z użyciem wartości z ComboBoxa jako argumentu.

Pobiera wynik zapytania, który zawiera wartości odżywcze dla danego posiłku.

Aktualizacja Macro Table:
Iteruje po wartościach odżywczych i umieszcza je w odpowiednich komórkach self.macro_table w kolumnie o indeksie col_index.
Dla czytelności wypisuje wybrany posiłek i jego wartości odżywcze na konsolę.
Aktualizacja dziennych sum wartości odżywczych:
Aktualizuje sumy wartości odżywczych dla danego dnia tygodnia (self.daily_nutrition_totals). Sumy te są uaktualniane na podstawie wartości odżywczych dla wybranego posiłku.
Aktualizacja Macro Table dla dziennych sum:
Iteruje po kluczach self.daily_nutrition_totals (czyli dniach tygodnia) i sumach wartości odżywczych.
Umieszcza te sumy w odpowiednich komórkach self.macro_table w kolumnie o indeksie col + 1.
Zamknięcie połączenia z bazą danych:
W bloku finally sprawdza, czy istnieje połączenie z bazą danych, a następnie je zamyka, zapewniając poprawność działania niezależnie od tego, czy wystąpił błąd czy nie.

```python
    def get_selected_meals(self):
        selected_meals = set(self.meal_table.GetCellValue(row, 0) for row in range(self.meal_table.GetNumberRows()) if
                             self.meal_table.GetCellValue(row, 0))
        return list(selected_meals)
```

Powyższa metoda `get_selected_meals` służy do pobrania unikalnych wybranych posiłków z pierwszej tabeli (`self.meal_table`). 

1. **Inicjalizacja zbioru `selected_meals`:**
   - Tworzy pusty zbiór (`set`), który będzie przechowywał unikalne wybrane posiłki.

2. **Iteracja po wierszach pierwszej tabeli:**
   - Iteruje przez wszystkie wiersze pierwszej tabeli (`self.meal_table`).
   - Sprawdza, czy komórka w pierwszej kolumnie (kolumna z nazwami posiłków) w danym wierszu zawiera niepusty tekst.

3. **Dodawanie unikalnych wartości do zbioru:**
   - Jeśli komórka w pierwszej kolumnie jest niepusta, dodaje jej wartość do zbioru `selected_meals`.

4. **Zwracanie listy unikalnych wybranych posiłków:**
   - Na koniec zamienia zbiór na listę (w celu łatwiejszego przetwarzania) i zwraca tę listę.

Metoda ta umożliwia uzyskanie listy unikalnych wybranych posiłków z pierwszej tabeli, pomijając puste wartości. Jest przydatna, gdy chcemy uzyskać pełną listę posiłków, które użytkownik wybrał, ignorując ewentualne puste komórki.

### Zapis do pliku 'menu.txt'

```python
    def save_plan(self, event):
        try:
            with open('menu.txt', 'w') as file:
                for col, day in enumerate(days_of_week):
                    file.write(f"{day}\n")
                    for row in range(4):
                        meal_name = self.meal_table.GetCellValue(row * 2, col)
                        combo_box_value = self.meal_table.GetCellValue(row * 2 + 1, col)
```

`save_plan` służy do zapisywania informacji o planie posiłków do pliku tekstowego `("menu.txt")`. Oto jej krótkie wyjaśnienie:

Otwieranie pliku do zapisu:

`with open('menu.txt', 'w') as file:` otwiera plik "menu.txt" do zapisu, zapewniając jednocześnie, że plik zostanie poprawnie zamknięty po zakończeniu operacji.
Iteracja po kolumnach dni tygodnia:
Iteruje przez wszystkie kolumny tabeli posiłków, gdzie każda kolumna reprezentuje jeden dzień tygodnia.
Zapisywanie informacji do pliku:
Dla każdego dnia tygodnia `day`, zapisuje go do pliku.
Następnie iteruje przez 4 wiersze, gdzie każdy wiersz reprezentuje jeden posiłek `row`.
Dla każdego posiłku pobiera jego nazwę `meal_name` z komórki w tabeli na odpowiedniej pozycji.
Pobiera również wartość z rozwijanej listy wyboru `combo_box_value`
Zapisywanie danych do pliku:
Zapisuje do pliku informacje o dniu tygodnia, nazwie posiłku i wybranej wartości z rozwijanej listy.
W efekcie ta metoda tworzy plik "menu.txt" zawierający informacje o planie posiłków dla każdego dnia tygodnia i odpowiadających im posiłków.

```python
                        ingredients = self.get_required_ingredients(combo_box_value)
                        recipe = self.get_recipe(combo_box_value)

                        file.write(f"{meal_name}: {combo_box_value}\n")
                        file.write(f"Wymagane składniki: {', '.join(ingredients)}\n")
                        file.write(f"Sposób przyrządzenia: {recipe}\n")
                    file.write("\n")

            print("Zapisano plan posiłków do pliku menu.txt")
        except Exception as e:
            print(f"Błąd podczas zapisywania planu posiłków: {e}")
```

Pobieranie składników i przepisu:

`ingredients = self.get_required_ingredients(combo_box_value)` pobiera wymagane składniki dla danego posiłku korzystając z funkcji get_required_ingredients.

`recipe = self.get_recipe(combo_box_value)` pobiera przepis dla danego posiłku korzystając z funkcji get_recipe.

Zapisywanie dodatkowych informacji do pliku:

Po zapisaniu podstawowych informacji (nazwa posiłku, wybrana wartość z rozwijanej listy), teraz następuje zapis dodatkowych informacji.

`file.write(f"Wymagane składniki: {', '.join(ingredients)}\n")` zapisuje wymagane składniki, łącząc je przecinkiem.

`file.write(f"Sposób przyrządzenia: {recipe}\n")` zapisuje sposób przyrządzenia posiłku.

 Zapisywanie separatora między dniami tygodnia:
`file.write("\n")` dodaje pustą linię po zapisaniu planu dla danego dnia, tworząc separator między dniami.

Obsługa błędów:
Całość znajduje się w bloku try-except, który przechwytuje ewentualne wyjątki podczas zapisywania planu posiłków i wypisuje odpowiedni komunikat.

```python
    def get_required_ingredients(self, meal_name):
        db_config = {
            'host': 'localhost',
            'user': 'root',
            'password': 'Hasło_TU',
            'database': 'Przepisy_PDI',
            'raise_on_warnings': True
        }

        connection = None
        ingredients = []

        try:
            connection = mysql.connector.connect(**db_config)
            cursor = connection.cursor()

            ingredients_query = "SELECT wymagane_skladniki FROM Przepisy WHERE posiłek = %s"
            cursor.execute(ingredients_query, (meal_name,))
            result = cursor.fetchone()

            if result:
                ingredients = result[0].split(',')  # Zakładamy, że składniki są oddzielone przecinkiem

        except mysql.connector.Error as err:
            print(f"Error: {err}")
        finally:
            if connection:
                connection.close()

        return ingredients
```

`get_required_ingredients` odpowiada za pobranie wymaganych składników dla danego posiłku z bazy danych. Poniżej jest krótkie wyjaśnienie tego kawałka kodu:

1. **Pobieranie danych z bazy danych:**
   - Funkcja tworzy połączenie z bazą danych, wykonuje zapytanie SQL do pobrania wymaganych składników dla danego posiłku (`ingredients_query`).
   - Wynik zapytania jest przechowywany w zmiennej `result`.

2. **Przetwarzanie wyniku:**
   - Jeśli wynik zapytania istnieje (`if result:`), to funkcja przypisuje składniki do zmiennej `ingredients`.
   - Założenie jest takie, że składniki są przechowywane w bazie danych jako jeden ciąg znaków, gdzie poszczególne składniki są oddzielone przecinkiem. Dlatego używamy metody `split(',')`, aby podzielić ten ciąg na listę składników.

3. **Obsługa błędów:**
   - Funkcja znajduje się w bloku `try-except`, który przechwytuje ewentualne błędy podczas komunikacji z bazą danych.

4. **Zamykanie połączenia:**
   - Blok `finally` gwarantuje zamknięcie połączenia z bazą danych, niezależnie od tego, czy operacje zakończyły się powodzeniem, czy wystąpił błąd.

W efekcie funkcja zwraca listę wymaganych składników dla danego posiłku.

```python
    def get_recipe(self, meal_name):
        db_config = {
            'host': 'localhost',
            'user': 'root',
            'password': 'TuHasło',
            'database': 'Przepisy_PDI',
            'raise_on_warnings': True
        }

        connection = None
        recipe = ""

        try:
            connection = mysql.connector.connect(**db_config)
            cursor = connection.cursor()

            recipe_query = "SELECT sposób FROM Przepisy WHERE posiłek = %s"
            cursor.execute(recipe_query, (meal_name,))
            result = cursor.fetchone()

            if result:
                recipe = result[0]

        except mysql.connector.Error as err:
            print(f"Error: {err}")
        finally:
            if connection:
                connection.close()

        return recipe
```

Funkcja `get_recipe` odpowiada za pobranie przepisu dla danego posiłku z bazy danych. Oto krótkie wyjaśnienie tego kawałka kodu:

1. **Pobieranie danych z bazy danych:**
   - Funkcja tworzy połączenie z bazą danych, wykonuje zapytanie SQL do pobrania przepisu dla danego posiłku (`recipe_query`).
   - Wynik zapytania jest przechowywany w zmiennej `result`.

2. **Przetwarzanie wyniku:**
   - Jeśli wynik zapytania istnieje (`if result:`), to funkcja przypisuje przepis do zmiennej `recipe`.

3. **Obsługa błędów:**
   - Funkcja znajduje się w bloku `try-except`, który przechwytuje ewentualne błędy podczas komunikacji z bazą danych.

4. **Zamykanie połączenia:**
   - Blok `finally` gwarantuje zamknięcie połączenia z bazą danych, niezależnie od tego, czy operacje zakończyły się powodzeniem, czy wystąpił błąd.

W efekcie funkcja zwraca tekst przepisu dla danego posiłku.

```python
if __name__ == '__main__':
    app = wx.App(False)
    frame = JMFIT(None, "JM-FIT")
    app.MainLoop()
```

`if __name__ == '__main__':` to część, która sprawdza, czy skrypt został uruchomiony bezpośrednio (a nie zaimportowany jako moduł do innego skryptu). Krótkie wyjaśnienie:

1. **`if __name__ == '__main__':`**
   - Ta linia kodu sprawdza, czy skrypt jest uruchamiany jako główny program (a nie zaimportowany jako moduł do innego skryptu).
   - `__name__` to specjalna zmienna w Pythonie, która zawiera nazwę bieżącego modułu. Gdy skrypt jest uruchamiany bezpośrednio, `__name__` przyjmuje wartość `'__main__'`.

2. **`app = wx.App(False)`**
   - Tworzy instancję klasy `wx.App`, która jest podstawową klasą do obsługi aplikacji wxPython.

3. **`frame = JMFIT(None, "JM-FIT")`**
   - Tworzy główne okno (`JMFIT`) aplikacji, przekazując `None` jako rodzica okna i ustawiając tytuł na "JM-FIT".

4. **`app.MainLoop()`**
   - Uruchamia pętlę główną aplikacji, co pozwala na obsługę zdarzeń i interakcję z użytkownikiem.

W rezultacie, cały ten fragment kodu inicjuje i uruchamia aplikację wxPython o nazwie "JM-FIT", tworząc główne okno `JMFIT`.




