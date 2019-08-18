
Über den Menüpunkt `Einstellungen -> Benutzer` gelangt man zur Benutzerverwaltung. In der Benutzerverwaltung werden alle Nutzer verwaltet, die die die Anwendung verwendet dürfen.

## Benutzerübersicht

In der Benutzerübersicht werden alle existierenden Benutzer, die sich in der Anwendung anmelden können, aufgelistet.

![Users Overview](https://github.com/developeregrem/pve-examples/blob/master/images/users-overview.png) 

## Benutzer hinzufügen

Mit Klick auf _Benutzer Anlegen_ öffnet sich die Maske, um einen neuen Nutzer anzulegen.

![Users Add](https://github.com/developeregrem/pve-examples/blob/master/images/users-add.png)

## Benutzerdetails

Klickt man in der Benutzerübersicht unter Aktionen auf das Symbol ![Details](https://github.com/developeregrem/pve-examples/blob/master/images/details.png) erhält man die Detailansicht des Nutzers.

## Benutzer Bearbeiten

Klickt man in der Benutzerübersicht unter Aktionen auf das Symbol ![Bearbeiten](https://github.com/developeregrem/pve-examples/blob/master/images/edit.png) erhält man die Maske zum Bearbeiten eines existierenden Nutzers. Hier können alle Felder, wie bei dem Hinzufügen eines Nutzers bearbeitet werden.

## Benutzer löschen

Klickt man in der Benutzerübersicht unter Aktionen auf das Symbol ![Löschen](https://github.com/developeregrem/pve-examples/blob/master/images/delete.png) kann das ausgewählte Element gelöscht werden.

## Rollen

Die Anwendung sieht derzeit zwei Nutzerrollen vor, die beim Anlegen oder Bearbeiten eines Nutzer vergeben werden können:

* Admin
  > Der `Admin` darf auf alle Funktionen uneingeschränkt zugreifen und neue Nutzer hinzufügen.
* Nutzer
  > Der `Nutzer` besitzt folgende Einschränkungen:
  > * Kein Zugriff auf den Menüpunkt Einstellungen sowie aller Untermenüs (Benutzer, Niederlassungen, Preisliste, Reservierungsherkunft, Vorlagen)
  > * Keine Rechnungen löschen
  > * keine Einträge im Meldebuch löschen
  > * Kein Bearbeiten oder Löschen im Kassenbuch (hinzufügen ist erlaubt) 