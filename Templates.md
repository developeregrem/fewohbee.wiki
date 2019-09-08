# Übersicht
Templates (Vorlagen) können in der Pensionsverwaltung angelegt werden und in verschiedenen Bereichen der Anwendung wiederverwendet werden, um Exporte zu PDF oder E-Mail individuell gestalten zu können.

# Verwendung
Vorlagen können innerhalb der Anwendung für die folgenden Zwecke verwendet werden:

* Rechnung erzeugen (PDF)
* Konversationen für eine Reservierung
  * E-Mail an den Gast senden
  * allgemeine PDF als E-Mail Anhang (z.B. AGB)
  * reservierungsbezogene PDF Datei (z.B. Reservierungsbestätigung)
* DSGVO Export für einen Gast (PDF)
* Kassenbuch Export (PDF)

## Vorlagenübersicht
Die Vorlagen können unter Einstellungen -> Vorlagen verwaltet werden. Anbei eine beispielhafte Übersicht:

![Templates Overview](https://github.com/developeregrem/pve-examples/blob/master/images/templates-overview.png)

## Beispielvorlagen

Nutzt man die Anwendung zum ersten mal, bietet es sich an die bereitgestellten [Beispiele](https://github.com/developeregrem/pve-examples/tree/master/templates) zu kopieren und für seine Zwecke anzupassen.

### Vorgehen

1. Hierfür bitte den Inhalt der Beispiele aus der jeweiligen Beispieldatei von hier https://github.com/developeregrem/pve-examples/tree/master/templates kopieren.
2. In die Vorlagenübersicht der Anwendung wechseln und "Vorlage hinzufügen" anklicken.
3. Vorlagentyp auswählen und wie im Bild gezeigt in die Quelltextansicht wechseln.
![Quelltextansicht](https://github.com/developeregrem/pve-examples/blob/master/images/templates-examples.png)
4. In dieser Ansicht den kompletten Inhalt mit dem aus dem 1. Schritt kopierten Inhalt ersetzen und "Speichern" klicken.

Folgende Beispiele existieren:

| Beispieldatei        | Vorlagentyp           |
| ------------- |:-------------:| 
| [dsgvo-export.txt](https://github.com/developeregrem/pve-examples/blob/master/templates/dsgvo-export.txt)      | PDF für DSGVO Export | 
| [email-buchungsbestätigung.txt](https://github.com/developeregrem/pve-examples/blob/master/templates/email-buchungsbest%C3%A4tigung.txt)      | E-Mail Vorlage für Reservierungen     | 
| [kassenblatt.txt](https://github.com/developeregrem/pve-examples/blob/master/templates/kassenblatt.txt) | PDF Kassenblatt      |
| [pdf-reservierungsbestätigung.txt](https://github.com/developeregrem/pve-examples/blob/master/templates/pdf-reservierungsbest%C3%A4tigung.txt) | PDF Vorlage für Reservierungen |
| [rechnung-default.txt](https://github.com/developeregrem/pve-examples/blob/master/templates/rechnung-default.txt) | PDF Rechnung |

## Vorlage Anlegen
Den Verwendungszweck kann man unter "Vorlage hinzufügen" beim Anlegen auswählen, wie das folgende Bild zeigt:

![Templates New](https://github.com/developeregrem/pve-examples/blob/master/images/templates-new.png)