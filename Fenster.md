# MainView
![grafik](https://user-images.githubusercontent.com/74136980/194855314-7ffb8e0f-295c-4191-8230-3b607390a83e.png)
## Eingabefeld
Hier können mit dem "Add" Button neue Objekte hinzugefügt werden. <br>
Objektnamen dürfen sich mit vorhandenen Objektnamen doppeln, die Identifizierungsattribute (Ident) jedoch nicht.
## Objekt Widget
![](https://user-images.githubusercontent.com/74136980/194855889-cda71168-400a-436e-b06f-95015b642b2e.png) <br>
Hier Können Objekte zur bearbeitung ausgewählt und modifiziert werden. <br>
mit einem Rechtsklick öffnet sich ein Kontext Menü welches verschiedene Modifizierungen zulässt. <br>
Durch Klicken auf ein Objekt, wird das PropertySet Widget aktiviert.
## PropertySet Widget
![grafik](https://user-images.githubusercontent.com/74136980/194857964-786dbc06-39e5-4820-91cd-ad619ff68baa.png)
<br> Hier können neue PropertySets hinzugefügt und modifiziert werden. <br>
Die linke Spalte des PropertySet Widgets zeigt Hierbei die PropertySets an, welche das Objekt besitzt. <br>
Die rechte Spalte ist eine Vorschau der Attribute, die dem ausgewählten PropertySet zugewiesen sind. <br>
Um die Attribute zu bearbeiten ist ein **Doppelklick** auf das PropertySet- oder Attribut-Element notwendig. <br>
Dadurch öffnet sich das PropertySet Fenster <br>
<br>
# PropertySet Fenster
![grafik](https://user-images.githubusercontent.com/74136980/194860314-4e9b35c4-02fe-4abc-9983-b4cef30e42f5.png)
Das PropertySet Fenster ist die Repräsentation eines PropertySets. <br>
Um Attribute zu bearbeiten müssen diese in der Attribut Tabelle mit einem einfachen Klick ausgewählt werden. <br>
Per Doppelklick auf die RevitMapping Spalte kann außerdem das RevitMapping geändert werden.
(Dies ist sonst über das Mapping Fenster möglich). <br>
Mithilfe des Add/Update Buttons lassen sich (nach Ausfüllen des Namens und der annehmbaren Werte) Attribute hinzufügen/aktualisieren. <br>
Gelöscht werden können Attribute per Rechtsklick in der Attribut Tabelle. <br>
Falls ein Attribut mehr als nur einen Möglichen Wert annehmen darf, können mit dem Add Line Button weitere Zeilen hinzugefügt werden. <br>
Das Seperate Element erlaubt eine Trennung von Eingefügten Text (Strg+V) anhand des Seperator Wertes. <br>
Das DataType DropDown Element gibt an welchen Datentyp das Attribut annimmt. Zur Auswahl stehen: <br>
* xs:string   -> Text
* xs:bool     -> Ja/Nein
* xs:double   -> Dezimalzahl
* xs:int      -> Ganzzahl
