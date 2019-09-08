<a name="configuration"></a>
## Konfiguration

* die Datei `.env.dist` kopieren und in `.env` umbenennen

  `cp .env.dist .env`

* `.env` mit einem Texteditor öffnen und anpassen
  * erzeuge und setze einen zufälligen Wert für `APP_SECRET`

    > z.B. mittels `openssl rand 23 | sha1sum`

  * unter `DATABASE_URL` hier den Wert `db_password` mit dem Wert des Parameters `MYSQL_PASSWORD` ersetzen.
  * Um aus der Anwendung heraus Mails senden zu können, muss ein externer Mail Anbieter existieren. Die Zugangsdaten hierfür werden in den Parameter MAILER_URL eingetragen.

    > z.B.: `MAILER_URL=smtp://domain.tld:587?encryption=tls&auth_mode=login&username=<username>&password=<password>`

  * die restlichen Mail Parameter entsprechend der Beispiele in der Datei anpassen
