Aus [#24](https://github.com/chdoerr/Hafis-Homepage/issues/24)

### Die Liste mit Issues kann unübersichtlich lang sein -> filtern!
* Im Beispiel unten sind 18 Issues offen. Das ist schon fast zuviel, um
auf Anhieb das zu finden, was man sucht.<br>Natürlich sind 18 *offene* Issue definitiv zuviel, aber die Problematik
ergibt sich auch wenn man z.B. in alten Issues etwas sucht.
* ![screenshot 1](./i/Issues-filtern1.png)
* Zur Kategorisierung verwenden wir **Labels**. Diese kann man verwenden, um z.B. nur die Issues mit dem Label "Verbesserung" anzuzeigen:
* ![screenshot 2](./i/Issues-filtern2.png)
* Das oben war ein *positiver Filter*, d.h. wir haben (nur) Issues mit einem best. Label *ein*geblendet.<br>Was aber wenn wir Issues mit einem best. Label *aus*blenden wollen?<br> Dazu müssen wir in die Textbox "Filter" **hineinschreiben.** *Negative* Prädikate werden durch ein **vorangestelltes Minuszeichen** ausgedrückt.<br>Im folgenden Bild werden
  - alle Issue angezeigt... (`is:issue` - es gibt auch sog. "pull-requests")
  - ...die offen sind: `is:open`
  - ...und die **weder** Label `Wiki` **noch** `Doku` haben: `-label:Wiki -label:Doku`
* Der Issue-Filter (Text) lautet im ganzen: `is:issue is:open -label:Wiki -label:Doku`
* ![screenshot 3](./i/Issues-filtern3.png)
* **Den Filter wird man wieder los**, indem man einfach auf das "Issues"-Tab klickt, oder auf "Clear current search query, filters, and sorts":
* ![screenshot 4](./i/Issues-filtern4.png)
* Zum Schluss noch ein komplexeres Beispiel:<br> `is:issue is:open assignee:chdoerr -label:Wiki -label:Doku -label:Später`<br>
  zeigt alle Issues (`is:issue`), die
  * offen sind (`is:open`)
  * *und* an chdoerr "assigned" sind (`assignee:chdoerr`)
  * *und NICHT* das Label "Wiki" haben (`-label:Wiki`)
  * *und NICHT* das Label "Doku" haben (`-label:Doku`)
  * *und NICHT* das Label "Später" haben (`-label:Später`)
 
github-Hilfe (Englisch):  https://help.github.com/articles/searching-issues-and-pull-requests/