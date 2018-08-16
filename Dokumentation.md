# CreativeMenu
Ein CSS3 Menü für moziloCMS

## Funktionalität
Das CreativeMenu Plugin generiert ein Hauptmenü aus Haupt-Kategorien.

#### Hinweis:
Dieses Plugin war eine spezielle Entwicklung für devmount.de und arbeitet mit dem Frontend Framework [Foundation](http://foundation.zurb.com/). Eventuell sind weitere Anpassungen notwendig, damit es fehlerfrei funktioniert.

## Vorraussetzungen
Folgende Vorraussetzungen sind für das Counter Plugin notwendig:
- moziloCMS ab Version 2.0
- Foundation Framework

## Download
[CreativeMenu-master.zip](https://github.com/devmount-mozilo/CreativeMenu/archive/master.zip) [~24 KB]

## Installation

#### moziloCMS Installer
Das Plugin kann im moziloCMS Backend unter _Plugins_ installiert werden. Dazu die gepackte Plugindatei auswählen (.zip-Datei mit exakt dem gleichen Namen wie das Plugin selbst) und mit _Install_ bestätigen. Das jetzt aufgeführte CreativeMenu Plugin kann nun aktiviert und konfiguriert werden.

#### Manuell
Zur manuellen Installation des Plugins, wird ein Serverzugang wie FTP oder SSH benötigt.
- Die .zip-Datei entpacken und den Ordner CreativeMenu in das Pluginverzeichnis: `<moziloroot>/plugins/` von Mozilo hochladen.
- Ordner- und Dateirechte (chmod) auf 777 für Ordner und 666 für Dateien setzen.
- Im Backend unter Plugins das jetzt aufgeführte CreativeMenu Plugin aktivieren und die gewünschte Konfiguration setzen.

## Pluginsyntax

    {CreativeMenu}

Gibt das CreativeMenu zurück.

## Administratoreinstellungen
Folgende Administratoreinstellungen sind für dieses Plugin möglich (Defaultwerte sind im Backend grau in eckigen Klammern dargestellt):

- _Die erste Kategorie im Menü ignorieren_:
Hier kann festgelegt werden, ob erst ab der 2. Kategorie Menüpunkte erstellt werden sollen.
- _Maximale Anzahl an Menüpunkten_:
Hier kann eine Maximalanzahl an Menüpunkten gesetzt werden. Damit hält man die Menüpunktanzahl konstant und es gibt keine ungewollten überladenen Effekte.
- _Symbole (zeilenweise)_:
Mit dem Font WebSymbolsRegular können Buchstaben gesetzt werden, die den Symbolen des Fonts entsprechen. Jede Zeile repräsentiert dabei einen angezeigten Menüpunkt.
- _Untertitel (zeilenweise)_:
Hier können Untertitel für die jeweiligen Menüpunkte gesetzt werden. Jede Zeile repräsentiert dabei einen angezeigten Menüpunkt.

In der Beschreibung von Symbolen und Untertiteln steht jeweils, wieviele Menüpunkte aktuell aktiv sind, damit die entsprechende Anzahl an Zeilen gesetzt werden kann.

## Beispiel

    {CreativeMenu}

Ausgabe:

![creativemenu](https://cloud.githubusercontent.com/assets/5441654/24425597/0877e854-1405-11e7-9fab-fb4e0005d3dd.gif)

## Lizenz
Das Plugin steht unter der GNU General Public License (GPL) v3, oder frei nach Wahl jede folgende Version. Jegliche Hinweise auf Autor und Urheber müssen erhalten bleiben.

## Sonstiges

#### Quellen
Das Plugin arbeitet mit dem Frontend Framework Foundation. 
http://foundation.zurb.com

#### Sprachen
Frontend: Deutsch
Backend: Deutsch

---

Falls dir dieses Plugin gefällt — ich freue mich immer über eine kleine Unterstützung:

<p align="center">
  <a href="https://www.buymeacoffee.com/devmount" target="_blank">
  <img alt="Spendiere mir einen Kaffee" title="Spendiere mir einen Kaffee" src="https://user-images.githubusercontent.com/5441654/44213163-60a91100-a16d-11e8-9d5d-7d862cae7b7c.png">
  </a>
</p>