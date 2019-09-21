Aus [#24](https://github.com/meisl/hafis/issues/24)

### Die Liste mit Issues kann unübersichtlich lang sein -> filtern!
* Im Beispiel unten sind 18 Issues offen. Das ist schon fast zuviel, um
auf Anhieb das zu finden, was man sucht.<br>Natürlich sind 18 *offene* Issue definitiv zuviel, aber die Problematik
ergibt sich auch wenn man z.B. in alten Issues etwas sucht.
* ![screenshot 1](./i/Issues-filtern1.png)
* Zur Kategorisierung verwenden wir **Labels**. Diese kann man verwenden, um z.B. nur die Issues mit dem Label "Verbesserung" anzuzeigen:
* ![screenshot 2](./i/Issues-filtern2.png)
* Das oben war ein *positiver Filter*, d.h. wir haben (nur) Issues mit einem best. Label *ein*geblendet.<br>Was aber wenn wir Issues mit einem best. Label *aus*blenden wollen?<br> Dazu müssen wir in die Textbox "Filter" **hineinschreiben.** *Negative* Prädikate werden durch ein **vorangestelltes Minuszeichen** ausgedrückt.<br>Im folgenden Bild werden alle Issue angezeigt
  - die offen sind (= nicht closed)
  - und die **weder** Label `Wiki` **noch** `Doku` haben
* Der Issue-Filter (Text) lautet im ganzen: `is:open -label:Wiki -label:Doku`
* ![screenshot 3](./i/Issues-filtern3.png)
* ![screenshot 4](./i/Issues-filtern4.png)
 