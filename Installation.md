## Vorwort

Bevor die Anwendung verwendet werden kann, benötigt man einen Webserver, wo die Anwendung darauf laufen kann. 
> Es handelt sich bei der Pensionsverwaltungssoftware um eine Webanwendung, die mit jedem modernen Browser oder Smartphone aufgerufen werden kann. Es handelt sich hierbei **nicht** um eine Desktopsoftware, die z.B. mit einer .exe Datei einfach installiert wird.

## Anforderungen

Um das Tool nutzen zu können, benötigen man einen kleinen Webserver, der die folgenden Anforderungen erfüllt:

 - PHP 7.1.3 oder höher (php-intl extension muss installiert sein)
 - einen Webserver z.B. nginx oder apache
 - einen Datenbankserver (empfohlen wird mysql oder mariadb)

## Hardware

### Möglichkeiten

Grundlegend gibt es die folgenden Möglichkeiten, die Pensionsverwaltung einzusetzen:

* Installation der gesamten Software auf dem selben Arbeits-PC
* Nutzung eines Webservers im Internet
* **Installation der Software auf einen separaten Server, der sich nicht im Internet befindet.**

Da die Sicherheit der Daten und der Anwendung an erster Stelle steht, ist es empfehlenswert die Anwendung im selben Netzwerk zu betreiben, indem sich auch der oder die PCs befindet, mit denen die Unterkunft derzeit verwaltet wird.

Sofern in der Unterkunft nur Arbeits-PC existiert, wäre es grundlegend auch denkbar die Anwendung auf eben diesem PC mitzuinstallieren. Die bevorzugte Variante ist jedoch ein eigenes Stück Hardware anzuschaffen, auf dem ausschließlich die Anwendung läuft. Dies hat folgende Vorteile:

* Sollte der Arbeits-PC einmal ausfallen, sind alle Daten weiterhin verfügbar und nicht verloren.
* Der Zugriff kann von jedem Gerät PC oder Smartphone erfolgen, die Anwendung ist nicht an ein best. Gerät gekoppelt
* zentrale Verwaltung und Pflege der Anwendung

Anbei ein Schaubild, wie die Anwendung aktuell von mir selbst eingesetzt wird:

![PVE Hardware Setup](https://github.com/developeregrem/pve-examples/blob/master/images/setup-overview.png)

Auf der Rechten Seite im Bild ist der Server zu sehen, auf dem die notwendige Software (Web Server, Datenbank Server und PHP) sowie die Pensionsverwaltung selbst installiert sind. In dieser Konstellation ist der Zugriff auf das Gerät nur im "Heimnetzwerk" möglich. Aus dem Internet ist der Zugriff nicht möglich (es sei denn, dies wurde explizit im Router aktiviert).

Einige werden sich jetzt vermutlich denken, so ein separater Server ist doch groß und teuer. Dies muss in der heutigen Zeit nicht mehr sein. Die Pensionsverwaltung wurde von Beginn an so entwickelt, dass sie mit möglichst geringen Ressourcen auskommt. Die Installation erfordert daher nur einen Kleinstrechner, wie z.B. den Raspberry Pi 4 oder Odroid C2, welche es bereits für unter 100 Euro gibt. Hierbei handelt es sich um einen vollwertigen Rechner (ohne Monitor), der nur etwas größer ist als ein normales Smartphone. In diesen Kleinstrechnern befindet sich zum Teil auch die selbe Hardware (z.B Prozessor), wie in modernen Smartphones. 

Ich selbst habe zurzeit den [Odroid C2](https://www.hardkernel.com/shop/odroid-c2/) von hardkernel im Einsatz. 
Als Betriebssystem kommt das Linux derivat [Armbian](https://www.armbian.com/odroid-c2/) in der headless Variante zum Einsatz.
Um den Installationsaufwand gering zu halten habe ich die benötigte Software (siehe Anforderungen) in Form von Docker-Images und docker-compose vorkonfiguriert [hier](https://github.com/developeregrem/acme-php-nginx-dockerized) bereitgestellt.


