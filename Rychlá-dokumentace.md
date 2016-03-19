## Vytvoření hlavičky
Pro naši tabulku je možnost vytvořit hlavičku a to pomocí funkce addHeader(). S hlavičkou se dá pak pracovat stejně jako [se sloupcem](#vytvo%C5%99en%C3%AD-sloupce).
```php
$header = $grid->addHeader();
```

## Vytvoření nového řádku
Nový řádek vytvoříme pomocí funkce addRow().
```php
$row = $grid->addRow();
```

### Vytvoření sloupce
Nový sloupec v řádku vytvoříme pomocí addColumn($content). Funkce příjímá parametr content, který slouží jako obsah sloupce.
```php
$column = $row->addColumn("Zechy");
```

#### Práce se sloupcem
Sloupec nabízí funkce setLink a setLabel.
```php 
$column->setLink("http://seznam.cz"); // Vytvoří z textu v sloupci odkaz na seznam.cz
$column->setLabel("label label-success", "Popisek"); // Vytvoří label (span element), např. bootstrap label s danou třídou a popiskem.
```

#### Přidávání tlačítek
Sloupec můžeme nechat i bez textového obsahu a přidat mu tlačítka. K tomu slouží funkce sloupce addButton(), která má nepovinný parametr a to textový popisek.

Tlačítku zde opět přidělit odkaz přes setLink(), případně mu přidat ikonu přes setIcon(), která obsahuje jediný parametr a to třídu pro ikonu. V tlačítku se pak vytvoří element I s danou třídou.
```php
$column->addButton()
  ->setIcon("glyphicon glyphicon-pencil")
  ->setLink("?edituser");
```

## Společné metody
Všechny elementy navíc nabízejí několik společných metod.
```php
$element->setHtmlTemplate("td class='radek'"); // Nastaví definice elementu, ze kterého se vytvoří např. řádek. Každý řádek tak bude mít třídu radek.
$element->addClass("bg-primary"); // Přidá elementu nadefinovanou třídu. Příjímá také pole řetězců.
$element->setClass(array("bg-primary", "text-center")); // Přepíše pole $class
$element->addAttribute("title", "Title atribut"); // Přidá elementu atribut title
$element->setAttribute(array("title" => "title layout")); // Přepíše pole $attrs 
```
Funkci setHtmlTemplate podporuje i samotná třída gridu.
Veškeré settery podporují fluent rozhraní.