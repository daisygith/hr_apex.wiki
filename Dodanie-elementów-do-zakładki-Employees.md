## 1. Stworzenie tabeli employees z powiązaniami

Na podstawie poniższego diagramu dodano oraz skorelowano poszczególne elementy:

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_032.png" width="600">  

Tabela Employees:

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_033.png" width="400">  

Tabela CONTRACT [potrzebna aby uzupełnić kolumne TYPE_OF_CONTRACT w Employees]:

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_034.png" width="600">  

Przykładowe dane z tabeli CONTRACT:

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_035.png" width="400">  

Tabela DEPARTMENTS [potrzebna aby uzupełnić kolumne DEPARTMENT w Employees]: 
- przypisanie pracownika do danego działu

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_036.png" width="400">

Przykładowe dane z tabeli DEPARTMENTS:

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_037.png" width="600">

Ostatnią tabelą jest POSITION [powiązanie z DEPARTMENTS] :
- dla danego departamentu będą wyświetlać się dedykowane stanowiska

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_038.png" width="600">

Przykładowe dane z tabeli POSITION:

2. Wyświetlenie listy pracowników
3. dodanie wykresów na podstawie danych z tabeli
4. filtrowanie tabeli
5. dodanie przycisku "Add Employee" 
 - stworzenie modal dialog 