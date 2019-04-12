## Beispiel: Bilder für den Bereich "Aktuell" hochladen ("committen") ##

1. * Von der [repo-Hauptseite (github.com/meisl/hafis)](https://github.com/meisl/hafis)
     bis zum gewünschten Zielordner durchklicken (sh. [Im repo navigieren](https://github.com/meisl/hafis/wiki/Im-repo-navigieren)).
   * In diesem Bsp. ist das [`hafis/MyWebsite/Bilder/Aktuell`](https://github.com/meisl/hafis/tree/master/MyWebsite/Bilder/Aktuell)
   * Dort auf `Upload files` klicken:
   * ![screenshot1](https://github.com/meisl/hafis/blob/master/i/wiki/Bilder-hochladen1.jpg)
2. * In der nun erscheinenden Ansicht werden die Dateien ausgewählt, die in dem commit enthalten sein sollen:
   * ![screenshot2](https://github.com/meisl/hafis/blob/master/i/wiki/Bilder-hochladen2.jpg)
   * Bei Klick auf `choose your files` erscheint ein Dateidialog.
   * Dort die gewünschte Datei durch Klick markieren:
   * ![screenshot2a](https://github.com/meisl/hafis/blob/master/i/wiki/Bilder-hochladen2a_Dateidialog.png)
   * Tipp: `Strg` gedrückt halten und mit weiteren Klicks mehrere Dateien auf einmal auswählen.
   * oder einfach Vorgang wiederholen für jede (Bild-)Datei, die in diesem commit hochgeladen werden soll
   * **Alternativen** zum Dateidialog:
     - Bilder per Drag'n'drop auf das Browserfenster ziehen
     - Copy'n'Paste: mit `Strg`+`C` in Windows kopieren, dann im Browserfenster mit `Strg-V` einfügen
3. * Die ausgewählten Dateien werden zu github übertragen (sind aber noch nicht final im repo!)
   * Liste mit Dateien, die ins repo sollen überprüfen. Hier wurden zwei Dateien ausgewählt:
     - `Schyren-Cup+2017_1280x960.jpg`
     - `Schyren-Cup+20180711_175019_2064x1548.jpg`
   * Mit dem `X` rechts können einzelne Bilder wieder aus der Liste entfernt werden:
   * ![screenshot3](https://github.com/meisl/hafis/blob/master/i/wiki/Bilder-hochladen3.jpg)
   * (In diesem Bsp. wird `Schyren-Cup+20180711_175019_2064x1548.jpg` wieder aus der Liste entfernt.)
4. * Kurzen Kommentar unter "Commit changes" schreiben:
     - `+` steht für "ich füge etwas hinzu" (`-` hieße "ich lösche" und `*` "ich ändere")
     - `#4, #5:` betroffene Issues referenzieren (hier: [#4 Mehr Bilder!](https://github.com/meisl/hafis/issues/4) und [#5 Verbessere Aktuell](https://github.com/meisl/hafis/issues/5))
   * danach: kurz & kompakt *worum* es sich genau handelt (hier: "Bild vom Schyren-Cup 2017")
     - Unter 50 Zeichen ist ideal, aber 60 gehen schon auch noch.
       *Nicht* selber zählen - github meckert dann schon (sh. ganz unten)
     - Falls nötig mehr Beschreibung in das Feld darunter ("Add an optional extended description...")
   * ![screenshot4](https://github.com/meisl/hafis/blob/master/i/wiki/Bilder-hochladen4.jpg)
   * Wenn alles passt: Klick auf den grünen `Commit changes` button.

Das war's.

---

### Anhang: "Kurz = gut" ###
![screenshot5](https://github.com/meisl/hafis/blob/master/i/wiki/Bilder-hochladen5.jpg)
