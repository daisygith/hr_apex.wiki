Przechodzimy do aplikacji, szukamy przycisku **Create Page**

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_024.png" width="600"> 

-> Po kliknięciu pokaże nam się okno wyboru:

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_025.png" width="600"> 

Wybieramy **Blank Page** – jest to pusta strona – pokaże nam się okno jak na zrzucie poniżej 

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_026.png" width="600"> 

Sekcja **Page Deifinition**:
 - Page Number – program propronuje pierwszy możliwy numer (można wpisać dowolną,oprócz tych które są już pozajmowane),
 - Name – nazwa strony (będzie się wyświetlać w nawigacji),
 - Page Mode – Normal (jest to pełna strona)

Sekcja **Navigation**:
 - Use Breadcrumb – zaznaczone na „tak” – będzie wyświetlać się ścieżka dla danej strony, np. jeśli będzie to strona Employees – to na samej górze strony będzie wyświetlać się Employees,
Jeśli Employees będzie mieć podstrony to dla danej podstrony np. Profile będzie się wyświetlać Employees /Profile
 - Breadcrumb – wybór rodzaju Breadcrumb (w Oracle APEX można zdefiniować własne ustawienia),
 - Breadcrumb Parent Entry – zdefiniowanie strony nadrzędnej dla aktualnie tworzonej strony -  jeśli nie zostanie wypełniona aktualnie kreowana strona będzie stroną nadrzędną,
 - Use Navigation – wyświetlanie bocznego menu,
 - Navigation Preference : 
   - Create a new entry – dodanie nowej strony do nawigacji, dzięki temu użytkownik będzie mógł przejść do niej bezpośrednio,
   - Map to an existing entry – mapowanie do istniejącego wpisu, nie będzie można przejść bezpośrednio do nowej strony z menu nawigacyjnego.
 - Parent Navigation Menu Entry :
   - No parent selected – nie wybrano strony nadrzędnej
 - Icon – wybranie ikony, która będzie się wyświetlać przy nazwie strony

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_027.png" width="600"> 

**Widok strony Employee**

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_028.png" width="620"> 

Strona zawiera dwie zakładki – Employees (lista wszystkich pracowników) oraz Request time off.
Dodanie zakładek Employees i Request time off do strony Employee.
Tworzymy nowy region, który będzie się nazywał „Tabs” – w tym regionie skupimy się na „Identification” oraz „Appearance”
 - **Identification** ustawiamy Name, oraz Type – na Static Content
 - **Appearance** – Template ustawiamy jako Table Container, dodatkowo w Template Options można zaznaczyć „Remember Active Tab” – to znaczy że wybrana zakłada będzie zawsze „na wierzchu”.
Przydatne w przypadku np. po wprowadzeniu zmian na zakładce Request time off, w momencie dodania urlopu, aplikacja wracała by na pierwszą główną zakładkę.

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_029.png" width="620"> 

Następnie w Tabs dodajemy dwa subregiony Employees i Request.

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_030.png" width="220">

Aktualny widok strony Employee:

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_031.png" width="820">