Jede PropertySet Vorgabe besteht aus Attribut Vorgaben. <br>
Diese werden im PropertySet Fenster modifiziert.<br><br>
PropertySets können direkt Objekten zugeordnet werden oder ohne Objektzuordnung existieren. <br>
Objekten zugeordnete PropertySets werden über das [PropertySet Widget](https://github.com/c-mellueh/desiteRuleCreator/wiki/Fenster#propertyset-widget) ausgewählt. <br>
Wenn PropertySets nicht direkt einem Objekt zugeordnet sind, sondern nur als Vorlage für weiter PropertySets gelten, handelt es sich um [Predefined PropertySets](https://github.com/c-mellueh/desiteRuleCreator/wiki/Predefined-PropertySets). <br>
Diese werden über die Menüleiste im [MainView](https://github.com/c-mellueh/desiteRuleCreator/wiki/Fenster#mainview) unter "Predefined Psets" ausgewählt.<br>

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