# SerienRecorder Anleitung
## 1 Einleitung
Das SerienRecorder Plug-In erleichtert das Aufnehmen von Serien, indem für ausgewählte Serien automatisch Timer angelegt werden. Dabei überwacht das SerienRecorder Plug-In ob eine Folge bereits aufgenommen wurde oder nicht, sodass es zu keinen Mehrfachaufnahmen kommt.

Der Benutzer kann sog. Serien Marker von den Serien anlegen, die vom SerienRecorder überwacht werden sollen. Für jeden Serien Marker kann konfiguriert werden welche Staffeln in die Überwachung einbezogen werden.

Der SerienRecorder holt seine Informationen aus dem Internet, genauer gesagt von [www.wunschliste.de](http://www.wunschliste.de) – es ist auch zwingend notwendig, dass der Receiver eine Internetverbindung hat. Zusätzlich werden auch noch Serieninformationen und die Cover von [www.imdb.com](http://www.imdb.com) abgerufen. Der Dienst [www.wunschliste.de](http://www.wunschliste.de) bietet auf seiner Webseite für so gut wie alle Serien die Ausstrahlungstermine im deutschen Fernsehen an. Diese Informationen bereitet das SerienRecorder Plug-In auf und stellt eine Oberfläche zur Verfügung um die Lieblingsserien zu verwalten.
Es werden genaue Folgen-Informationen abgerufen, so können diese in den Timer und damit in die Aufnahmeinformationen mit aufgenommen werden, also z. B. „S01E10 – Der Baum“. Als Ausnahme können mittlerweile aber auch Sonderfolgen mit z.B. S01 oder Folge 345 (ohne Staffel) vom SerienRecorder verarbeitet werden, die Staffel muss aber auch hier angegeben sein. 

Wird eine Serie also nicht erkannt oder aufgenommen, immer erst bei Wunschliste nachschauen ob diese Kriterien erfüllt wurden. 

![Beispiel einer Seite von Wunschliste.de](https://raw.githubusercontent.com/wiki/einfall/serienrecorder/images/SR_Wunschliste_de.png)</center>

### 1.1 Installation
Das Plug-In kann über den Feed installiert werden oder manuell über ein ipkg. Die aktuelle Release Version ist immer im github unter Releases zu finden: [https://github.com/einfall/serienrecorder/releases](https://github.com/einfall/serienrecorder/releases).
Im [VU+ Support Forum](http://www.vuplus-support.org) gibt einen Support Threads: [http://www.vuplus-support.org/wbb3/index.php?page=Thread&threadID=60724&pageNo=1](http://www.vuplus-support.org/wbb3/index.php?page=Thread&threadID=60724&pageNo=1)
Unter folgender Adresse findet man ein How-To wie man ein IPKG manuell installiert: [http://www.dream-multimedia-tv.de/download/HowTo-Plugins-installieren.pdf](http://www.dream-multimedia-tv.de/download/HowTo-Plugins-installieren.pdf)

Nach der Installation ist das SerienRecorder Plug-In unter „Erweiterungen“ zu finden.
Das Plug-In wird ständig weiterentwickelt, die angepassten Programmdateien werden zum Testen öffentlich zugänglich gemacht, bis dann irgendwann daraus die nächste Release Version entsteht. Wer die neuesten Funktionen testen möchte kann sich die aktuelle Beta-Version des Plug-Ins laden. Es muss an dieser Stelle darauf hingewiesen werden, dass eine Beta-Version eine Testversion ist und u.U. in manchen Situationen zu Abstürzen oder ungewünschtem Verhalten führen kann, sie wird also auf eigene Gefahr benutzt.

[https://github.com/einfall/serienrecorder](https://github.com/einfall/serienrecorder)

Unten rechts findet man den Knopf „Download ZIP“ damit wird der komplette Sourcecode des Plug-In's als ZIP auf den Computer geladen – über FTP können dann die entsprechenden Dateien auf dem Receiver ausgetauscht werden. Die Dateien sind nach der Installation in folgendem Verzeichnis auf dem Receiver zu finden:

`/usr/lib/enigma2/python/Plugins/Extensions/serienrecorder`

**WICHTIG:**

Das Herzstück des Plug-In's ist eine SQLite3-Datenbank (siehe Kapitel A.1). Bei manchen Images ist SQLite3 nicht standardmäßig installiert, und muß deshalb nachinstalliert werden. Das funktioniert z.B. via TelNet mit dem Befehl:

`opkg install python-sqlite3`

Für die vollständige Funktionalität des SerienRecorders sind außerdem folgende Plug-Ins nötig:
* EPG-Translator von @Kashmir: zum Ansehen von YouTube-Trailern
* Wikipedia von @Kashmir: sucht auf Wikipedia nach Informationen zur Serie
* VPS: zur Berücksichtigung der VPS-Zeiten bei der Erstellung der Timer
* Opera Webbrowser: zum Ansehen dieser Anleitung
* EPGRefresh: Um einen automatischen Suchlauf nach einer Aktualisierung des EPGs durchzuführen (benötigt mindestens die EPGRefresh Version 2.1.1)

### 1.2 Der erste Start
Beim ersten Start des SerienRecorder werden die Daten von Wunschliste eingelesen, was je nach Internetverbindung etwas dauern kann. Gestartet wird beim ersten mal mit allen aktuellen internationalen Serien vom heutigen Tag, auf allen Sendern. Möchte man auch noch die folgenden Tage sehen, kann man mit Hilfe der Channel+/Channel- Tasten die Tage vor oder zurück blättern. Je nachdem wie schnell die Internetverbindung bzw. der Receiver ist kann das Abrufen einige Sekunden dauern.

Das ganze sieht dann so aus: 
![SerienPlaner (Haupt)-Ansicht](https://raw.githubusercontent.com/wiki/einfall/serienrecorder/images/SR_Erster_Start.png)
Am unteren Bildschirmrand werden immer die Funktionen angezeigt, die im aktuellen Kontext möglich sind, und mit welcher Taste der Fernbedienung sie aufgerufen werden können. Da es recht viele Optionen gibt, wechselt die Anzeige nach ein paar Sekunden. Mit den Pfeiltasten kann man durch die Liste blättern, zeilenweise (Pfeil hoch/runter) oder seitenweise (Pfeil links/rechts).

Bevor man mit dem SR arbeiten und aufnehmen kann, müssen erst die Sender zugeordnet werden (s. auch Kapitel 3). Dazu gehen wir mit der <span style="Color:green">grünen</span> Taste auf Sender zuordnen und sehen folgendes Bild:

![Sender-Zuordnung](https://raw.githubusercontent.com/wiki/einfall/serienrecorder/images/SR_Sender_Zuordnung.png)
Hier können wir jetzt mit der roten Taste Sender aktivieren oder deaktivieren. Sollte in der Spalte STB-Channel kein Sender angezeigt werden, so muss dieser noch mit der OK Taste manuell aus unserer Senderliste hinzugefügt werden. In der Spalte alt.STB-Channel kann noch ein zusätzlicher alternativer Sender zum Aufnehmen gewählt werden, z.B. zum Sender SIX HD noch alternativ die SD Version.