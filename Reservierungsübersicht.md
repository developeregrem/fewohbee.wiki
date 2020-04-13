
Über den Menüpunkt `Reservierungsübersicht` gelangt man zum Herzstück der Pensionsverwaltung. Hier wird das Reservierungsbuch mit allen Reservierungen dargestellt.

## Übersicht

In der Übersicht werden alle existierenden Reservierungen aufgelistet.

![Objects Overview](https://github.com/developeregrem/pve-examples/blob/master/images/reservation-overview.png) 

Gefiltert werden kann nach Niederlassung und Zeitraum.

Auf der linken Seite der Tabelle sind die Zimmer zu sehen. Die oberste Zeile der Tabelle zeigt die Wochentage. Wochenenden werden hier grau hervorgehoben.

## Hinzufügen

Reservierungen können auf zwei Wege hinzugefügt werden.

* Über den Button _Reservierung hinzufügen_
* oder noch schneller, durch Markieren des Zeitraumes in der Tabelle (Gelb hervorgehobener Bereich im Bild unten.) Hierfür die linke Maustaste ab dem ersten Feld gedrückt lassen, bis zum Zieltag ziehen und Taste loslassen.

![Reservation Add](https://github.com/developeregrem/pve-examples/blob/master/images/reservation-add-1.png)

Anschließend startet der Prozess zum Hinzufügen:

![Reservation Add](https://github.com/developeregrem/pve-examples/blob/master/images/reservation-add-2.png)

Im ersten Schritt hat man die Möglichkeit ein weiteres Zimmer der Reservierung hinzuzufügen bzw. den Status der Reservierung zu setzen (Bestätigt oder Option, indem man auf ![Bearbeiten](https://github.com/developeregrem/pve-examples/blob/master/images/edit.png) klickt) und die Anzahl an Personen im Zimmer zu definieren.

> Bestätigte Reservierungen werden `grün` dargestellt, mit Option `gelb`.

Mit einem Klick auf `Weiter` gelangt man zum nächsten Schritt, zum Hinzufügen des Gastes:

![Reservation Add](https://github.com/developeregrem/pve-examples/blob/master/images/reservation-add-3.png)

Hier hat man die Möglichkeit nach bereits existierenden Gästen zu suchen oder einen neuen Gast anzulegen.

Wurde ein Gast ausgewählt oder angelegt, gelangt man zur Übersicht der Reservierung.

![Reservation Add](https://github.com/developeregrem/pve-examples/blob/master/images/reservation-add-4.png) 

Über den Menüpunkt `Gäste in diesem Zimmer` können weitere Gäste hinzugefügt werden. Sollte derjenige der Reserviert hat nicht der Gast sein, so kann dies ebenfalls über diesen Menüpunkt angepasst werden.

![Reservation Add](https://github.com/developeregrem/pve-examples/blob/master/images/reservation-add-5.png)

> Klickt man auf ![Bearbeiten](https://github.com/developeregrem/pve-examples/blob/master/images/edit.png) werden die Stammdaten des Gastes bearbeitet. Möchte man einen anderen Gast auswählen, muss man den existierenden aus der Liste Löschen und über das + Symbol den neuen Gast auswählen.

> Konversationen sind erst nach dem Speichern möglich.

> Alle Einstellungen lassen sich im Nachgang noch bearbeiten.

Zum Abschluss auf `Speichern` klicken.

![Reservation Add](https://github.com/developeregrem/pve-examples/blob/master/images/reservation-add-6.png)

## Details

Klickt man in der Übersicht auf eine Reservierung erhält man die Detailansicht.

![Reservation Add](https://github.com/developeregrem/pve-examples/blob/master/images/reservation-details.png)

Über das Feld `Rechnungen` unten links, kann für diese Reservierung direkt eine Rechnung angelegt werden oder vorhandene Rechnungen als PDF Exportiert werden.

## Konversationen

In diesem Reiter können E-Mails und Dokumente auf Basis von [Vorlagen](https://github.com/developeregrem/fewohbee/wiki/Templates) an den Gast gesendet werden.

![Konversation](https://github.com/developeregrem/pve-examples/blob/master/images/reservation-conversation-1.png)

Mit Klick auf + wird eine neue Konversation hinzugefügt. Im ersten Schritt kann man weitere Reservierungen hinzufügen.

![Konversation 2](https://github.com/developeregrem/pve-examples/blob/master/images/reservation-conversation-2.png)

> Reservierungen werden für das Befüllen der Platzhalter von Vorlagen verwendet. Möchte man z.B. eine Reservierungsbestätigung für mehrere Zimmer senden, so müssen alle in der Bestätigung enthaltenen Buchungen hier hinzugefügt werden.

Mit Klick auf Weiter werden alle Verfügbaren Vorlagen angezeigt:

![Konversation 3](https://github.com/developeregrem/pve-examples/blob/master/images/reservation-conversation-3.png)

Am Beispiel "Reservierungsbestätigung PDF" ist gezeigt, dass die Platzhalter nun mit den Inhalten der gewählten Reservierung(en) befüllt werden:

![Konversation 4](https://github.com/developeregrem/pve-examples/blob/master/images/reservation-conversation-4.png)

Wählt man in der Vorlagenauswahl die Vorlage (E-Mail) "Reservierungsbestätigung" aus, so kann man den Text der E-Mail und Anhänge anpassen:

![Konversation 6](https://github.com/developeregrem/pve-examples/blob/master/images/reservation-conversation-6.png)

Durch Klick auf `+` kann man auswählen, welche Datei im Anhang hinzugefügt werden soll. Hierbei können bereits der Reservierung hinzugefügte Dokumente oder neue (aus Vorlage) ausgewählt werden.

![Konversation 5](https://github.com/developeregrem/pve-examples/blob/master/images/reservation-conversation-5.png)

> Durch Klick auf das Symbol ![Download](https://github.com/developeregrem/pve-examples/blob/master/images/download.png) kann man sich die gespeicherten Dokumente vor dem Versandt noch einmal ansehen.

> Hinweis:
> Um E-Mails aus der Anwendung heraus versenden zu können muss ein externer Mailanbieter verwendet werden. Dies kann z.B. der eigene Mailserver sein, der für den Versandt der geschäftlichen Mails verwendet wird. Der Mailserver muss in der Anwendung konfiguriert sein. Siehe: [Konfiguration](https://github.com/developeregrem/fewohbee/wiki/Konfiguration) oder [Konfiguration mit Docker](https://github.com/developeregrem/fewohbee/wiki/Docker-Setup#configuration).

## Bearbeiten

In der Detailansicht sind alle Werte bearbeitbar. Hierfür klickt man bei dem jeweiligen Bereich auf das Symbol ![Bearbeiten](https://github.com/developeregrem/pve-examples/blob/master/images/edit.png).

## Löschen

Klickt man in der Detailansicht auf Löschen kann die Reservierung gelöscht werden.

> Eine Reservierung kann nur gelöscht werden, wenn ihr keine Rechnung zugewiesen wurde.