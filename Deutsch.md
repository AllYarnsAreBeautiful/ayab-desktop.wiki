# Schritt fuer Schritt

## 1. Installation des AYAB Shields in die Maschine

Anleitungsvideo:
https://vimeo.com/99870358

## 2. Download der aktuellen AYAB Version

**Windows:**

1. Loeschen eines eventuell bereits vorhandenen Ordners C:\ayab-windows\
2. Download von: **[AYAB 0.8](http://andz.net/ayab/res/ayab-0.80-windows.exe)**
3. Entpacken des Inhalts im Downloadverzeichnis und verschieben des Ordners 
4. Ausführen des Setups und Installieren in den vorgeschlagenen Ordner (etwa C:\ayab-windows-0.8\)

**Linux:**

1. Installation der benoetigten Abhaengigkeiten

z.B. fuer Ubuntu/Debian

```bash
sudo apt-get install python-qt4 python-pip python-dev
```

z.B. fuer openSuSe

```bash
sudo zypper install python-pip python-qt4 python-virtualenv
```

2. Erstellen einer virtuellen Umgebung und installieren von AYAB im aktuellen Ordner

```bash
virtualenv --system-site-packages venv/
source venv/bin/activate
pip install ayab
```

Start von AYAB mit

```bash
ayab
```

(weiter Informationen siehe https://pypi.python.org/pypi/ayab/0.8)

## 3. Installation des Arduino Treibers

**Windows:**

Falls noch keine [Arduino IDE](http://www.arudino.cc) auf dem System vorhanden ist:

Ausfuehren der Datei

```bash
C:\ayab-windows\drivers\dpinst-amd64.exe
```

bzw.

```bash
C:\ayab-windows\drivers\dpinst-x86.exe
```

zur Installation der Arduino Treiber.

**Linux:**

nicht notwendig, es wird vorausgesetzt dass avrdude im PATH vorhanden ist (dies ist i.d.R. der Fall, wenn die Arduino IDE installiert ist)


## 4. Starten der AYAB Software
**Windows:**

Starten von ayab.exe aus dem Installationsverzeichnis

**Linux:**

```bash
ayab
```

## 5. Aufspielen der AYAB Firmware auf den Arduino (nur beim ersten Start notwendig)

(Hier auch als Videotutorial: https://vimeo.com/105064325)

* Bitte sicherstellen, dass der Arduino per USB mit dem Computer verbunden ist! **(Hinweis: Vor dem ersten Aufspielen der Firmware kann es sein, dass der Piepser einen Dauerton von sich gibt. Dies kann unterbunden werden, indem der Piepser ausgesteckt wird bis die Firmware erstmalig aufgespielt wurde)**
* Starten der AYAB GUI
* Menü "Werkzeuge -> AYAB Firmware aufspielen
* Auswählen des Ports, an dem der Arduino angeschlossen ist
  (wahrscheinlich **COM4** (Windows) oder **/dev/ttyACM0/** (Linux))
* Auswählen des Arduino Modells (**UNO** oder **MEGA**)
* Auswählen der neuesten Firmware Version (**latest**)
* Klick auf den **Flash** Button, 10sec warten.
* Schließen des Firmware Flashing Utility
* Der Arduino sollte nun bereit sein, um zu stricken!

**Wichtig für Linux Benutzer:**

Vor dem Flashen der Firmware muss sichergestellt sein, dass der eigene Benutzer genügend Rechte besitzt, um die USB Schnittstelle nutzen zu dürfen:

```bash
sudo usermod -a -G tty [userName]
sudo usermod -a -G dialout [userName]
```

## 6. Stricken

Hier ein Tutorial Video von Zaubermerline: [Youtube](https://youtu.be/TTIm8ezC0HY)

* Vorbereiten der Strickmaschine zum Mustersticken (Anschlag, einige Reihen Stricken, ...)
* Bitte sicherstellen, dass der Arduino per USB mit dem Computer verbunden ist!
* Starten der AYAB GUI
* Mit //Datei öffnen// eine passende Bilddatei von der Festplatte öffnen
* Auswählen des Ports, an dem der Arduino angeschlossen ist (wahrscheinlich **COM4** (Windows) oder **/dev/ttyACM0** (Linux))
* Einstellen der Strickparameter
** Anzahl der Farben (2 - 6, mehr als 2 sind experimentell)
** Startzeile
** Startnadel/Stopnadel (dies muss den tatsächlich genutzten Nadeln entsprechen)
** Musterposition (links, mittig, rechts)
** Maschinentyp (Einzelbett oder Doppelbett)
* Klick auf **Konfigurieren**
* Klick auf **Stricken!**
* Folgen der Anweisungen auf dem Bildschirm

## 7. Bedienhinweise
folgen!