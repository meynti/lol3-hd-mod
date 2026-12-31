# Gefundene und behobene Fehler

Wir haben alte Spielerberichte zu Lands of Lore III (Version 1.07a) gesammelt und einzeln geprüft. Als behoben steht hier nur, was wir im Spiel bestätigt haben. **Achtung, die Liste verrät Teile der Handlung.**

## Behoben: Fehler in Aufgaben

| Bericht | Ergebnis |
|---|---|
| Sioned (Aufgabe der Talamari) lässt sich nicht abschließen | Das Spiel vergaß, sich die Befreiung zu merken. Dawn erkennt sie jetzt, auch in alten Spielständen. |
| Der blaue Edelstein ist nicht mehr zu bekommen | Wer zuerst ein anderes Nest untersuchte, sperrte das richtige. Das passiert nicht mehr. |
| Priestergilde: Die fünf Kräuter lassen sich nicht abgeben | Nach dem dritten geschlossenen Portal ersetzte das Spiel Boris durch eine Figur, die den Auftrag nicht annimmt. Boris bleibt jetzt, solange der Auftrag läuft. |
| Der Wirt im Blue Deer Inn nimmt die Miete nicht mehr an | War die Miete beim Schließen eines Portals offen, blieb das Gespräch hängen. Er nimmt das Gold jetzt wieder. |
| Vulkanwelt: Der Aufzug fährt ohne den Spieler hoch | Wer vom anfahrenden Aufzug sprang, saß unten fest. Die Plattform kommt jetzt nach etwa zwei Sekunden zurück. Ob die alten Berichte genau das meinen, wissen wir nicht. |
| Victorias Laden bleibt geschlossen | Wer den Laden zwischen dem zweiten und dem dritten Portal nicht betreten hatte, stand danach vor geschlossenen Läden. Sie gehen jetzt auf, sobald Victoria zurück ist. |

Die Korrekturen ändern keine Spieldateien. Abschalten: in `LoL3HD.ini` unter `[Game]` den Wert `BugFixes=0` setzen.

## Behoben: Abstürze und Bildfehler

- Mehrere Abstürze beim Gebietswechsel und beim Zurückkehren in ein besuchtes Gebiet
- Ein Absturz auf Breitbild mit bunten Kästchen in der Leiste
- Hart abgegrenzte dunkle Vierecke unter Kreaturen
- Ein Absturz beim Zeigen auf bestimmte Hinweisschilder
- Feine Lücken zwischen Wänden
- Lampen flackerten so stark, dass ganze Räume blinkten, zum Beispiel in der Kanalisation
- Ranken, Bäume und Zäune waren an manchen Stellen senkrecht abgeschnitten
- In Wasserfällen blitzten grüne Streifen und Löcher auf
- Manche Texturen waren verrutscht oder hatten blaue Löcher, je nachdem, welchen Weg man vorher gegangen war
- Türen hatten einen Spalt zum Hindurchsehen, waagerechte Wandfugen zeigten blaue Streifen
- Wände änderten beim Laufen ihr Aussehen, bunte Fenster ihre Farbe
- Neues Licht an Häusern und Türen sprang beim Näherkommen plötzlich an
- Das Fenster mit den letzten Gesprächen (Rechtsklick auf das Zauberbuch) war im Breitbild zerrissen und ging in der englischen Fassung nicht auf
- In Säulen, die hoch und runter fahren, fuhr ein sichtbarer Schlitz mit
- Lavawände flackerten, im Himmel war eine Kante zu sehen
- Neben Portalen und Leuchteffekten waren ein blauer Kasten und weiße Streifen zu sehen
- Im Breitbild stand manchmal ein schwarzer senkrechter Strich im rechten Bildteil
- Über einem Tor schwebten Heckenstücke, in einer Nische erschien ein falsches Bild

## Kein Fehler

| Bericht | Ergebnis |
|---|---|
| Leina gibt keine Belohnung | Kein Fehler: Sie braucht das Begnadigungsschreiben. Es liegt bei den drei Orks im Wald. |
| Erledigte Aufgaben bleiben im Tagebuch | So gewollt: Sie werden durchgestrichen. |
| Das Spiel fragt im Wald nach der CD | Das kommt nur, wenn eine Spieldatei nicht lesbar ist. |
| Ein Tor im Hof der Festung Gladstone öffnet nie | Dahinter liegt nur eine leere Nische ohne Ausgang, vermutlich gestrichener Inhalt. Dem Spieler entgeht nichts, deshalb unverändert. |

## Offen oder nicht geändert

| Bericht | Ergebnis |
|---|---|
| Hängenbleiben an einer Wand in Draracles Höhle | Ungelöst: Die genaue Stelle ist nicht bekannt, eine Suche in der Karte fand nichts Eindeutiges. |
| Ein seltener Absturz | Ungelöst: Er trat nur in unserem Testbetrieb auf, die Ursache ist nicht bekannt. |
| Der Stab von Rix verschwindet | Nicht nachstellbar: Beim Tragen, Tauschen, Gebietswechsel und nach dem Neuladen blieb er da. Beim Abnehmen verschwindet nur ein Zusatzeintrag auf dem Schusswaffenplatz. |
| Rhynn erkennt den Spieler nicht wieder | Nur ein Schönheitsfehler im Gespräch, nicht geändert. |
| Nesträuber-Augen lassen sich nicht werfen | Der Text verspricht es, im Originalprogramm fehlt die Funktion. Nicht geändert. |
| Der parfümierte Schal ist nicht zu finden | Er liegt in keiner Karte, vermutlich gestrichener Inhalt. Nicht geändert. |
| Im englischen Spiel steht beim Laden „Not enough available video RAM“ | Harmlos: Die Meldung kommt vom Originalprogramm und hat nichts mit deiner Grafikkarte zu tun. Das Spiel lädt normal weiter. Nicht geändert. |
| Spielstände der deutschen Fassung im englischen Spiel | Das Originalspiel kann sie nicht laden. Ein Versuch kann das Spiel abstürzen lassen. Bitte nur Spielstände derselben Sprache verwenden. |
