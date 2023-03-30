# Mapping Script
einige Authorensoftwares sind noch nicht in der Lage korrekt mit Propertysets zu arbeiten. <br>
Teilweise werden dabei alle Attribute in ein einzelnen Propertyset gespeichert. <br>
Um dennoch eine korrekte Zuordnung zu in Propertysets zu gewährleisten, kann das MappingScript genutzt werden. <br>
<img width="601" alt="image" src="https://user-images.githubusercontent.com/74136980/227134067-295a2519-37e3-40b5-af68-60edff766a8c.png"> <br>
Bei der erstellung des MappingScripts wird nach dem namen des Propertysets gefragt, welches alle Attribute enthält. <br> 
Diese werden nach Ausführung des Scriptes in die richtigen Propertysets "verschoben".

# Building Structure Script
Um die geforderte Aggregationsstruktur umzusetzen wird intensiv mit IfcGroup gearbeitet. Damit die Bauwerksstruktur nicht händisch erstellt werden muss, wurde das [create_building_structure](https://github.com/c-mellueh/SOM-GUI/blob/master/desiteScripts/create_building_structure.js) Script erstellt. <br>
Damit die Bauwerksstruktur erfolgreich erstellt werden kann, benötigt jedes Element ein Gruppenattribut (in der Regel Gruppierung:idGruppe). <br>
Dieses folgt dem Schema "Abkürzung_Lokalisierung_Abkürzung_Lokalisierung_*" <br>
Neben dem Script muss auch eine Abkürzungsdatei generiert werden.<br>
Hierfür muss im Desite Projektordner ein Unterordner "DB_scripts" erstellt werden. <br>
Anschließend wird die Abkürzungsdatei erzeugt und unter dem Namen "abkuerzungen.json" in den Unterordner "DB_scripts" eingefügt. <br>
<img width="601" alt="image" src="https://user-images.githubusercontent.com/74136980/227135760-0973399c-1b40-4dbe-894f-2b3232a52c71.png"> <br>

Das Script "bookmark_scripts.js" muss in Desite Importiert und ausgeführt werden. <br>
Im Anschluss können die Lesezeichen aus der "bookmarks.bkxml" in Desite eingelesen werden:
<img width="601" alt="image" src="https://user-images.githubusercontent.com/74136980/228822669-84299f34-05de-4ca0-ad37-5133f63f9b2b.png">

