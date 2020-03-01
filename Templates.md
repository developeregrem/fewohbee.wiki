# Übersicht
Templates (Vorlagen) können in der Pensionsverwaltung angelegt werden und in verschiedenen Bereichen der Anwendung wiederverwendet werden, um Exporte zu PDF oder E-Mail individuell gestalten zu können. Dabei werden definierte Platzhalter verwendet, welche bei der Generierung an der jeweiligen Stelle mit den echten Daten ersetzt werden.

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

### Folgende Beispiele existieren:

| Beispieldatei        | Vorlagentyp           |
| ------------- |:-------------:| 
| [dsgvo-export.txt](https://github.com/developeregrem/pve-examples/blob/master/templates/dsgvo-export.txt)      | PDF für DSGVO Export | 
| [email-buchungsbestätigung.txt](https://github.com/developeregrem/pve-examples/blob/master/templates/email-buchungsbest%C3%A4tigung.txt)      | E-Mail Vorlage für Reservierungen     | 
| [kassenblatt.txt](https://github.com/developeregrem/pve-examples/blob/master/templates/kassenblatt.txt) | PDF Kassenblatt      |
| [pdf-reservierungsbestätigung.txt](https://github.com/developeregrem/pve-examples/blob/master/templates/pdf-reservierungsbest%C3%A4tigung.txt) | PDF Vorlage für Reservierungen |
| [rechnung-default.txt](https://github.com/developeregrem/pve-examples/blob/master/templates/rechnung-default.txt) | PDF Rechnung |

## Vorlage Anlegen
Den Vorlagentyp kann man unter "Vorlage hinzufügen" beim Anlegen auswählen, wie das folgende Bild zeigt:

![Templates New](https://github.com/developeregrem/pve-examples/blob/master/images/templates-new.png)

Vorlagen können mithilfe des Editors optisch an die eigenen Bedürfnisse angepasst werden.

Das Feld `zusätzliche Paramater (JSON-String)` beinhaltet Parameter, die Einfluss auf das exportierte PDF Dokument haben.
* orientation - Orientierung
  * 'P': Portrait (Hochformat)
  * 'L': Landscape (Querformat)
* die anderen haben, entsprechend ihrer Namensgebung, Auswirkungen auf die Seitenränder (Angaben in Pixel)

Darüber Hinaus können je nach Vorlagentyp verschiedene Bausteine in die Vorlage eingefügt werden. Diese Platzhalter werden dann bei dem eigentlichen Export mit den jeweiligen Daten gefüllt. Somit kann in dieser Übersicht eine allgemeingültige Vorlage für z.B. Rechnungen erstellt werden. Die Platzhalter werden dann beim Erzeugen einer ausgewählten Rechnung mit den realen Werten ersetzt.

### Baustein/Platzhalter hinzufügen

Durch Klick auf das ![Add Template](https://github.com/developeregrem/pve-examples/blob/master/images/templates-template.png) Symbol im Editor, werden alle verfügbaren Platzhalter angezeigt. Die Liste variiert, je nach ausgewähltem Vorlagentyp.

![Add Template](https://github.com/developeregrem/pve-examples/blob/master/images/templates-template-add.png)

Anschließend wählt man über die Liste den Platzhalter aus, den man einfügen möchte und klickt auf "Speichern".

Der Platzhalter wird an der Stelle eingefügt, wo sich der Cursor befindet.

Anbei ein Beispiel, für den Vorlagentyp PDF Rechnung:

![Template Example Insert](https://github.com/developeregrem/pve-examples/blob/master/images/templates-template-insert.png)

> Im Hintergrund wird HTML Code erzeugt (siehe Ansicht: Quelltext im Editor). Wer Erfahrung mit HTML/CSS besitz, kann die Optik der Ausgabe beliebig anpassen, auch über die Möglichkeiten des WYSIWYG-Editors hinaus. Zur PDF Erzeugung wird der HTML Coder herangezogen.

## Bearbeiten

Klickt man in der Übersicht unter Aktionen auf das Symbol ![Bearbeiten](https://github.com/developeregrem/pve-examples/blob/master/images/edit.png) erhält man die Maske zum Bearbeiten. Hier können alle Felder, wie bei dem Hinzufügen, bearbeitet werden.

## Löschen

Klickt man in der Übersicht unter Aktionen auf das Symbol ![Löschen](https://github.com/developeregrem/pve-examples/blob/master/images/delete.png) kann das ausgewählte Element gelöscht werden.
