## Oczekiwany widok 

Widok ten zawiera 2 karty, które mają podpięte linki :

1. karta przejdzie na stronę employees [id: 4]          
2. karta przejdzie na stronę projects [id: 9]
> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_001.png" width="600"> 

Nowo utworzony projekt w Oracle Apex, będzie zawierał 3 strony: 

0 - Global Page, 1 - Home, 9999 - Login Page.

Karty zostaną dodane na stronie Home, ale najpierw trzeba, stworzyć tabelę - GLOBAL_TAB. [można nazwać dowolnie]

Możemy ją stworzyć poprzez:

**Object browser** → **Table** → **Create table **
lub
**SQL Commands**

Tabela przedstawia się następująco:
> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_002.png" width="600"> 

W **GLOBAL_TAB** znajdują się następujące dane:
> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_003.png" width="700"> 

Przechodzimy do strony Home:
> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_004.png" width="700"> 

Na Components prawym przyciskiem myszy (wybieramy) → Create region → Pojawi się nowy region → zmieniamy typ na “Cards” [jak poniżej na screenie]
> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_005.png" width="700"> 

Do danego regionu musimy podpiąć odpowiednią tabelę (domyślnie pokaże nam się taki widok → trzeba zwrócić uwagę na **Source** → w **Type** ustawione jest **Table/View**)
> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_006.png" width="600"> 

> [!WARNING]
Zmiana z **Table/View** na **SQL Query**

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_007.png" width="600"> 

**W SQL Query**:
```
SELECT distinct * FROM (
    SELECT
        GT.NAME_TAB card_title, 
        GT.DESCRIBE,
        GT.ICON,
        CASE
            WHEN GT.link IS NOT NULL THEN 
            APEX_UTIL.PREPARE_URL(
                p_url => 'f?p=' || :APP_ID || ':' || GT.link || ':' || :APP_SESSION || '::',
                p_checksum_type => 'SESSION'
            )
            ELSE NULL
        END AS LINK,
        GT.COLOR,
        GT.ORD
    FROM GLOBAL_TAB GT
)
ORDER BY ORD;
```

Przeanalizujmy powyższy kod:

Pierwszy SELECT wykorzystuje **distinct** → usuwa ewentualne duplikaty, które mogłyby pojawić się w wyniku wewnętrznego SELECT-a.

W drugim SELECIE pobierane są:
 - NAME_TABLE przypisane do CARD_TITLE, 
 - DESCRIBE, 
 - ICON, 
 - COLOR,
 - ORD.

Następnie dodany jest **CASE** <br>
w **CASE** zawarta jest reguła że jeśli kolumna link nie jest pusta to przy pomocy **APEX_UTIL.PREPARE_URL** tworzymy link odnoszący się do danej podstrony.

> [!NOTE]
[APEX_UTIL.PREPARE_URL](https://docs.oracle.com/database/apex-5.1/AEAPI/PREPARE_URL-Function.htm#AEAPI160) →
 służy do bezpiecznego generowania linków (URL) wewnątrz aplikacji APEX. Pomaga tworzyć poprawne odnośniki między aplikacjami, z uwzględnieniem sesji i  
sum kontrolnych (checksum), które zabezpieczają aplikację przed manipulacją w adresie URL.

Budowa podstawowego linku:
**'f?p=' || :APP_ID || ':' || GT.link || ':' || :APP_SESSION || '::'**

> [!NOTE]
‘[f?p=](https://docs.oracle.com/en/database/oracle/apex/24.2/htmdb/understanding-legacy-url-syntax.html#GUID-F249FDCA-972B-4DFB-A51B-DD127AAB9C35)’ → specjalny format używany do nawigacji między stronami aplikacji.
(po takim formacie wiemy że to jest link APEX - tworzy strukturę adresu URL, który identyfikuje lokalizację i adres ORACLE APEX, ID aplikacji, numer strony i ID sesji) <br>
**:APP_ID** → przekazanie ID bieżącej aplikacji GT.link → jest ID zawarte w kolumnie LINK w tabeli GLOBAL_TAB <br>
**:APP_SESSION** → jest to bieżący identyfikator sesji użytkownika <br>
**‘::’** → pomija resztę parametrów

> [!NOTE]
**p_checksum_type => 'SESSION'** — oznacza, że suma kontrolna jest ważna tylko w bieżącej sesji.
 W tabeli w kolumnie LINK znajdują się numery stron, np. 4 dla strony Employees. <br>
[checksum - to ciąg znaków wygenerowany na podstawie danych, który służy do sprawdzenia czy dane nie zostały zmienione lub uszkodzone. Np. jeśli ktoś zmieni URL, to link nie będzie działał.]

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_008.png" width="600"> 

### W dalszej części przejdziemy do zakładki “Attributes” żeby sformatować wygląd Kart.

APPEARANCE:
 - Layout → Grid 
 - Grid Columns → 2 columns [ do wyboru jest Auto lub 2 - 5 kolumn]
 - CSS Classes można dodać żeby edytować klasy css w CSS dla całej strony

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_009.png" width="600"> 

Po dodaniu Powyższych ustawień - widok będzie przedstawiał dwie poziome kreski

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_010.png" width="720"> 

Ustawienia w CARD:<br>
w CSS Classes wpisujemy atrybut **&COLOR!ATTR.**

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_011.png" width="720"> 

Można zauważyć że po tak zastosowanym zapisie karty zmieniły kolory. <br>
Kolory te zostały pobrane z tabeli GLOBAL_TAB z kolumny COLOR.

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_012.png" width="720"> 

> [!NOTE]
Zapis [&COLOR!ATTR.](https://docs.oracle.com/en/database/oracle/apex/24.2/htmdb/about-using-substitution-strings.html?utm_source=chatgpt.com#GUID-88BD90DE-202E-480C-891E-543C2D9740D6) mówi nam “wstaw wartość COLOR, ale tak, aby była bezpieczna i poprawna jako CSS class (atrybut HTML). <br>
[ATTR ](https://docs.oracle.com/en/database/oracle/apex/24.2/htmdb/controlling-output-escaping-in-substitution-strings.html#GUID-CA3ABA44-D03D-4396-A527-B160F1FFE933)- ucieka od zarezerwowanych znaków w kontekście HTML.

Poniżej został przedstawiony przykład z podglądu kodu z przeglądarki, widać że do atrybutu klasy został dodany “u-color-3” - [GLOBAL_TAB - kolumna COLOR], odpowiada to zakładce “Projects”.

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_013.png" width="720"> 

Następnie przechodzimy do “Title”:<br>
W Column pokażą nam się wszystkie kolumny z tabeli → wybieramy “CARD_TITLE” 

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_014.png" width="620"> 

Na stronie pojawią nam się dwa tytuły : Employees oraz Projects

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_015.png" width="720"> 

Przechodzimy do Icon and Badge i ustawiamy:
 - Icon Source → Icon Class Column
 - Icon Column → ICON [to nasza kolumna z tabeli GLOBAL_TAB - tam zostały wybrane i dodane Ikony APEX (można je sprawdzić tutaj → [ICON ](https://oracleapex.com/ords/r/apex_pm/ut/icons)]
 - Icon Position → Start

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_016.png" width="620"> 

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_017.png" width="720"> 

Żeby była możliwość podpięcia linków pod stworzone karty, trzeba dodać Akcję do danego Body [w Components] - Akcję dla “CARDS” [CARDS - jest Body].

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_018.png" width="520"> 

Po kliknięciu prawym przyciskiem na “Actions” pojawi nam się “Create Actions” → wybieramy tą opcję

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_019.png" width="520"> 

W “Identification” wybieramy FULL CARD, 
“Link” Type → zmieniamy na Redirect to URL [po zdefiniowaniu odpowiedniego Linku → karta nas przekieruje dokładnie pod przygotowany adres URL].

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_020.png" width="520"> 

W polu Target wpisujemy **&LINK.**
> [!NOTE]
Ten zapis oznacza podstawienie kolumny o nazwie LINK z SQL Query przypisanego do regionu Cards.
APEX wstawia wartość tej kolumny dla każdego wiersza osobno, dzięki czemu każda karta może mieć inny URL.

Przykład: <br>
 Jeśli w tabeli GLOBAL_TAB kolumna LINK dla:
 - Employees ma wartość 4,
 - Projects ma wartość 9 <br>
to: <br>
 - pierwsza karta otrzyma link do strony 4,
 - druga karta do strony 9.
APEX podstawia to automatycznie na etapie renderowania regionu.

> [!NOTE]
&LINK. działa tylko wtedy, gdy region jest oparty o Query i kolumna LINK znajduje się w SELECT. ( w omawianym przypadku !!)

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_021.png" width="520"> 

Najeżdżając na daną kartę, można sprawdzić dany adres:

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_022.png" width="620"> 

Na koniec żeby zmienić styl kart należy przejść do Region poszukać “Appearance”, następnie zmienić ustawienia w **Template Options** (moje ustawienia):

Common :<br>
 - General → odznaczone 
 - Header →  Hidden
 - Style → Style B <br>

Advanced:
 - Top Margin, Bottom Margin, Left Margin, Right Margin → Large

> <img src="https://github.com/daisygith/hr_apex/blob/main/screen/screen_023.png" width="620">


