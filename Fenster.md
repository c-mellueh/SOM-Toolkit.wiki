# MainView
![grafik](https://user-images.githubusercontent.com/74136980/194855314-7ffb8e0f-295c-4191-8230-3b607390a83e.png)
## Eingabefeld
<img src="https://user-images.githubusercontent.com/74136980/194863268-dd3e8d6e-a95b-4a7d-bf73-bab3f4ec52cf.png" width = "500">

Hier können mit dem "Add" Button neue Objekte hinzugefügt werden. <br>
Objektnamen dürfen sich mit vorhandenen Objektnamen doppeln, die Identifizierungsattribute (Ident) jedoch nicht.
## Objekt Widget
<img src="https://user-images.githubusercontent.com/74136980/194863203-0ef16d5a-42f5-45a3-87cc-a3344be4af71.png" width = "500">

Hier Können Objekte zur bearbeitung ausgewählt und modifiziert werden. <br>
mit einem Rechtsklick öffnet sich ein Kontext Menü welches verschiedene Modifizierungen zulässt. <br>
Durch Klicken auf ein Objekt, wird das PropertySet Widget aktiviert.
## PropertySet Widget
<img src="https://user-images.githubusercontent.com/74136980/194862880-3d1ecb51-9032-4255-9828-744deeff9e36.png" width = "500">
<br> Hier können neue PropertySets hinzugefügt und modifiziert werden. <br>
Die linke Spalte des PropertySet Widgets zeigt Hierbei die PropertySets an, welche das Objekt besitzt. <br>
Die rechte Spalte ist eine Vorschau der Attribute, die dem ausgewählten PropertySet zugewiesen sind. <br>
Um die Attribute zu bearbeiten ist ein Doppelklick auf das PropertySet- oder Attribut-Element notwendig. <br>
Dadurch öffnet sich das PropertySet Fenster <br>
<br>

# PropertySet Fenster

![grafik](https://user-images.githubusercontent.com/74136980/194863579-19904b50-6856-4a6f-8102-258a73cc4679.png)

Das PropertySet Fenster ist die Repräsentation eines PropertySets. <br>
## Attribut Tabelle
Um Attribute zu bearbeiten müssen diese in der Attribut Tabelle mit einem einfachen Klick ausgewählt werden. <br>
Per Doppelklick auf die RevitMapping Spalte kann außerdem das RevitMapping geändert werden.
Per Rechtsklick auf Elemente in der Tabelle können diese gelöscht oder Umbenannt werden.
(Dies ist sonst über das Mapping Fenster möglich). <br>
## Add/Update Button
Mithilfe des Add/Update Buttons lassen sich (nach Ausfüllen des Namens und der annehmbaren Werte) Attribute hinzufügen/aktualisieren. <br>
## Add Line Button
Falls ein Attribut mehr als nur einen Möglichen Wert annehmen darf, können mit dem Add Line Button weitere Zeilen hinzugefügt werden. <br>
## Seperator Element
Das Seperate Element erlaubt eine Trennung von Eingefügten Text (Strg+V) anhand des Seperator Wertes. <br>

## Data Type Dropdown
gibt an, welchen Datentyp das Attribut annimmt. Zur Auswahl stehen: <br>
* xs:string   -> Text
* xs:bool     -> Ja/Nein
* xs:double   -> Dezimalzahl
* xs:int      -> Ganzzahl

## Value Type Dropdown
gibt an, welchen Typ die Wertvorgaben annehmen. Zur Auswahl stehen: <br>
* List -> Attribut darf nur Attribute Values Entsprechen
* Range -> Attribut muss im Wertebereich der Attribute Values liegen
* Format -> Attribut muss der/den Regular Expressions in den Attribute Values entsprechen