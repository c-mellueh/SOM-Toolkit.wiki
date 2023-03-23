# Mapping Script
einige Authorensoftwares sind noch nicht in der Lage korrekt mit Propertysets zu arbeiten. <br>
Teilweise werden dabei alle Attribute in ein einzelnen Propertyset gespeichert. <br>
Um dennoch eine korrekte Zuordnung zu in Propertysets zu gewährleisten, kann das MappingScript genutzt werden. <br>
<img width="601" alt="image" src="https://user-images.githubusercontent.com/74136980/227134067-295a2519-37e3-40b5-af68-60edff766a8c.png"> <br>
Bei der erstellung des MappingScripts wird nach dem namen des Propertysets gefragt, welches alle Attribute enthält. <br> 
Diese werden nach Ausführung des Scriptes in die richtigen Propertysets "verschoben".

# Building Structure Script
Um die geforderte Aggregationsstruktur umzusetzen wird intensiv mit IfcGroup gearbeitet. Damit die Bauwerksstruktur nicht händisch erstellt werden muss, wurde das [create_building_structure](https://github.com/c-mellueh/SOM-GUI/blob/master/desiteScripts/create_building_structure.js) Script erstellt. <br>


