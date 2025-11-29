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

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_039.png" width="600">
> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_040.png" width="600">


## 2. Dodanie przycisku "Add Employee"

Przechodzimy do strony Employee, w <b>Tabs</b> na elemencie Employees klikamy prawym przyciskiem myszy, wybieramy <b>Create Button</b>
> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_041.png" width="300">

Po prawej stronie w zakładce <b>Button</b> w IDENTIFICATION zmieniamy Button Name na ADD_EMPLOYEE (po kliknięci Enter, Label powinno się samo zmienić).
Następnie w LAYOUT w Slot zmieniamy na Next [przycisk ustawi się po prawej stronie regionu].
* w zależności od wybranego rodzaju slotu przycisk będzie zmieniał swoje położenie (*więcej w <b>Dodatki</b>).

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_042.png" width="700">

Wygląd strony po dodaniu przycisku

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_043.png" width="700">

## 3. Utworzenie okna modal dialog Add Employee

Przechodzimy do głównej strony projektu, klikamy **Create page**, wybieramy **Blank page**, przechodzimy dalej, w **Page Definition** w ustawieniu 
**Page Mode** wybieramy **Modal Dialog** 
(Modal dialog to strona w formie okna dialogowego, otwierana poprzez np. przycisk.)
W tym projekcie modal dialog ADD_EMPLOYEE ma id: 101.
> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_044.png" width="700">

Przechodzimy do strony Employee, do przycisku **ADD_EMPLOYEE**,
w sekcji _BEHAVIOR_, w Action mamy kilka opcji, dla przycisku wybieramy **Redirect to Page in a different Application**
(ustawienie **Redirect to Page in a different Application**, mówi o tym że możemy zrobić przekierowanie do innej strony w danej aplikacji z dodatkowymi atrybutami resetowania paginacji, ustawienia wartości requestów itp.)
> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_045.png" width="700">

Po wybraniu tej wyżej opisanej opcji, pokaże nam się dodatkowe pole **Target** -> klikamy na _No link Defined_
Pokaże nam się okno **Link Builder - Target**
> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_046.png" width="700">

Jedynie co aktualnie musimy zrobić to w sekcji Target w Page wyszukujemy strone ADD_EMPLOYEE o id: 101.
> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_047.png" width="700">

Zapisujemy dane ustawienia oraz stronę.
W aplikacji na stronie Employee, po wybraniu przycisku **Add Employee** pokaże nam się puste okno.
> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_048.png" width="700">

## 4. Dodanie formularza do modal dialog ADD_EMPLOYEE

6. Wyświetlenie listy pracowników
7. dodanie wykresów na podstawie danych z tabeli
8. filtrowanie tabeli
