# Übersicht
Templates (Vorlagen) können in der Pensionsverwaltung angelegt werden und in verschiedenen Bereichen der Anwendung wiederverwendet werden, um Exporte zu PDF oder E-Mail individuell gestalten zu können.

> Das Anlegen einer Vorlage ist derzeit noch nicht sehr intuitiv und erfordert für eine speziellere Verwendung noch etwas Expertenwissen (z.B. HTML/Twig). Es ist daher ratsam die bereitgestellten [Beispiele](https://github.com/developeregrem/pve-examples/tree/master/templates) als Basis zu nehmen und sukzessiv anzupassen.

# Verwendung
Vorlagen können innerhalb der Anwendung für die folgenden Zwecke verwendet werden:

* Rechnung erzeugen (PDF)
* Konversationen für eine Reservierung
  * E-Mail an den Gast senden
  * allgemeine PDF als E-Mail Anhang (z.B. AGB)
  * reservierungsbezogene PDF Datei (z.B. Reservierungsbestätigung)
* DSGVO Export für einen Gast (PDF)
* Kassenbuch (PDF)

## Vorlagenübersicht
Die Vorlagen können unter Einstellungen -> Vorlagen verwaltet werden. Anbei eine beispielhafte Übersicht:

![Templates Overview](https://github.com/developeregrem/pve-examples/blob/master/images/templates-overview.png)

## Vorlage Anlegen
Den Verwendungszweck kann man unter "Vorlage hinzufügen" beim Anlegen auswählen, wie das folgende Bild zeigt:

![Templates New](https://github.com/developeregrem/pve-examples/blob/master/images/templates-new.png)