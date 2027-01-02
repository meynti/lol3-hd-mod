# Changelog – LoL3 HD Mod

## Deutsch

### v0.9.1

- Neu: F5 speichert schnell, F9 lädt den Schnellspeicherstand. Es gibt immer nur einen, er steht im Menü „Laden“ in der Liste. In der Bildmitte steht kurz „Gespeichert“. Abschalten mit „QuickSave=0“ in LoL3HD.ini.
- Neu: Der automatische Spielstand steht jetzt auch in der Liste „Laden“. Autospeichern und normale Spielstände bleiben, wie sie sind.
- Neu: „Mausbewegungstempo“ im Spielmenü (Optionen, Diverse Steuerungen) regelt jetzt, wie schnell das Bild am Bildschirmrand mitschwenkt. Mitte = wie bisher, nach links langsamer. Der Mauszeiger bleibt gleich schnell.

### v0.8.0

- Neu: Das Hauptmenü füllt jetzt den ganzen Bildschirm, mit gemalten Seiten passend zum Menübild.
- Neu: Schräge Kanten von Mauern, Dächern und Figuren werden geglättet, auch mit neuem Licht. Abschalten mit „EdgeSmoothing=0“ in LoL3HD.ini.
- Neu: Mit einem Gegenstand oder Stapel in der Hand tauscht ein Linksklick auf ein belegtes Fach beides, auch Stapel gegen Stapel.
- Neu: Die Schalter in LoL3HD.ini heißen jetzt englisch. Deine Werte werden beim Update übernommen, die alte Datei bleibt als LoL3HD-alt.ini liegen. Alte Namen gelten weiter.
- Behoben: In Säulen, die hoch und runter fahren, fuhr ein sichtbarer Schlitz mit. Dieser Fehler steckt schon im Original.
- Behoben: Lavawände flackerten, und im Himmel war eine Kante zu sehen.
- Behoben: Neben Portalen und Leuchteffekten waren ein blauer Kasten und weiße Streifen zu sehen.
- Behoben: Im Breitbild stand manchmal ein schwarzer senkrechter Strich im rechten Bildteil.
- Behoben: Über einem Tor schwebten Heckenstücke, und in einer Nische erschien ein falsches Bild.
- Behoben: Harte Kanten in Fels- und Höhlenwänden, Splittermuster auf Granittreppen, Holzmaserung auf Seilen. Die Fachwerkwand an den Docks ist jetzt auch neu.
- Schöner: Rosenhecken haben Tiefe zwischen den Blättern, eine fleckige Mauer in Draracles Höhle ist neu gebaut.
- Behoben: Einige erledigte Aufgaben blieben im Tagebuch offen stehen.
- Behoben: Nach einem abgebrochenen Update rechnete das Setup fast alles neu. Jetzt macht es dort weiter, wo es aufgehört hat.

### v0.7.0

- Neu: Untertitel für Gespräche im Spiel, mit einstellbarer Größe, Farbe und Hintergrund. Einschalten mit „Untertitel=1“ in LoL3HD.ini. Zwischenfilme haben keine.
- Neu: Fenstermodus, einschalten mit „Fenster=1“ in LoL3HD.ini. Vollbild bleibt die Vorgabe.
- Neu: Im Spielmenü unter „Tastenzuweisung“ gehen jetzt auch Kombinationen mit Strg, Alt und Umschalt, die Maustasten 4 und 5 und das Mausrad.
- Neu: Umschalt + Linksklick nimmt oder legt einen ganzen Stapel. Abschalten mit „StapelBewegen=0“ in LoL3HD.ini.
- Neu: Das Sichtfeld im Breitbild lässt sich mit „Sichtfeld“ in LoL3HD.ini einstellen, 60 bis 88 Grad.
- Neu: Das Setup bietet „Nur Fehlerkorrekturen“ an. Das Bild bleibt dann wie im Original, und es wird nichts hochgerechnet.
- Behoben: Das Fenster hinter dem Rechtsklick aufs Zauberbuch war im Breitbild zerrissen. In der englischen Fassung öffnete es sich gar nicht.
- Behoben: Das neue Licht an Häusern und Türen sprang beim Näherkommen plötzlich an, zum Beispiel in Gladstone. Jetzt ist es schon aus der Ferne da.
- Behoben: Auf sehr breiten Bildschirmen zeigte die Karte die Werkzeuge am Rand doppelt.
- Sicherer: Wird ein Update unterbrochen, auch mehrmals, ist danach wieder die alte Fassung vollständig da. Updates ohne gültige Signatur werden nur noch abgelehnt.
- Sicherer: Reicht die Grafikkarte für eine Einstellung nicht aus, wählt das Spiel selbst eine sparsamere.
- Sicherer: Spiegelung und Eckenschatten sind für NVIDIA-Treiber einfacher aufgebaut. Stürzt der Grafiktreiber trotzdem ab, lässt das Spiel beide beim nächsten Start von selbst aus.

### v0.6.3

- Behoben: Wände veränderten beim Laufen ihr Aussehen, mal glatt, mal rau. Das neue Licht war in manchen Bildern falsch ausgerichtet.
- Behoben: Neue Flächen blitzten beim ersten Anblick kurz weiß auf, zum Beispiel das Rinnsal in der Kanalisation.
- Behoben: Bunte Fenster wechselten beim Laufen ihre Farbe.
- Behoben: Manche Texturen waren verrutscht oder hatten blaue Löcher, je nachdem, welchen Weg man vorher gegangen war, zum Beispiel am großen Eisengitter. Dieser Fehler steckt schon im Original.
- Behoben: Türen hatten einen Spalt, durch den man hindurchsehen konnte.
- Behoben: Blaue Streifen in waagerechten Wandfugen, zum Beispiel in der Schankstube.
- Behoben: Die Zeichen laufender Zauber wanderten beim Öffnen des Inventars. Sie bleiben jetzt am linken Rand.

### v0.6.2

- Behoben: Ranken, Bäume, Zäune und andere durchsichtige Bilder waren an manchen Stellen senkrecht abgeschnitten, ein Stück fehlte je nach Blickrichtung. Das galt für das ganze Spiel und schon für das Original. Abschalten mit „GanzeRanken=0“ in LoL3HD.ini.
- Behoben: In Wasserfällen blitzten grüne Streifen und Löcher auf, zum Beispiel links vom Buch im ersten Gebiet.
- Behoben: Einige Farbkleckse an den Wänden der zerstörten Stadt waren fast verschwunden.
- Behoben: Der Lichtschein von Laternen schien noch durch freistehende Bäume und Sträucher.
- Neu: Beim Start über das Symbol sieht das Spiel nach, ob es ein Update gibt, und fragt „Jetzt laden“ oder „Überspringen“. Ohne Internet startet es einfach. Abschalten mit „UpdateSuche=0“ in LoL3HD.ini.
- Behoben: Lampen flackerten so stark, dass ganze Räume blinkten, vor allem in der Kanalisation. Das gilt auch ohne neues Licht. Sie flackern jetzt sanft, einstellbar mit „Flackern“ in LoL3HD.ini.
- Behoben: Der Lichtschein von Laternen schien durch Bäume, Ranken und Gitter hindurch und legte sich über die Leiste unten.
- Behoben: Das neue Licht war rund um Laternen zu grell, vor allem aus der Nähe. Die Helligkeit richtet sich jetzt enger nach dem Original.
- Behoben: Ranken und Hecken hatten am Rand abgeschnittene Blätter und lose Reste.
- Behoben: Ein seltener Absturz beim Wechsel in ein anderes Gebiet.

### v0.6.0

- Neu: Neues Licht in allen Gebieten. Lampen, Fackeln und Laternen beleuchten Wände, Böden und Möbel wirklich, mit Tiefe, Glanz, Spiegelungen und weichen Schatten in den Ecken. Die Helligkeit bleibt wie im Original.
- Neu: Ultrabreite Bildschirme (21:9) werden ganz ausgefüllt.
- Neu: Die Einstellungen in LoL3HD.ini sind erklärt und geprüft. Ein falscher Wert schadet nicht, dann gilt die Vorgabe. Eine Anleitung mit Beispielen steht auf GitHub.
- Neu: Mit „Aufloesung“ in LoL3HD.ini läuft das Spiel auf schwachen Grafikkarten schneller, das Bild bleibt im Vollbild.
- Besser: Die Grafikoptionen im Spiel können das Bild nicht mehr verschlechtern oder den falschen Treiber wählen. Der Helligkeitsregler bleibt.
- Behoben: Sechs Aufgaben und Läden des Originals konnten hängen bleiben, zum Beispiel Sioned, der blaue Edelstein und Victorias Laden. Die ganze Liste steht auf GitHub.
- Behoben: Ein Absturz beim Zeigen auf bestimmte Hinweisschilder.
- Behoben: Manche Kreaturen standen auf einem hart abgegrenzten dunklen Viereck.
- Behoben: Feine Lücken zwischen Wänden werden wieder geschlossen.
- Behoben: Ein Absturz beim Zurückkehren in ein schon besuchtes Gebiet.
- Das neue Licht berechnet dein PC selbst. Du kannst es im Setup auch weglassen, es kostet Rechenzeit und Grafikleistung.

### v0.4.0

- Neu: Fast 300 Mauern, Böden, Felsen, Rinden und Flächen der Portalwelten bestehen jetzt aus echten Fotoscans (CC0). Bisher waren sie nur hochgerechnet.
- Neu: Wasserfall, Bücherreihen und Flecken am Boden sind neu gemacht.
- Neu: Zwei Gemälde und das Bild der Erde stammen jetzt aus freien Aufnahmen desselben Bildes.
- Besser: Tannen sind dichter und kräftiger grün, tote Nadelbäume in Gladstone wieder kahl.
- Besser: Hecken, Efeu und Ranken haben wieder Tiefe. Rosen und Schneetannen sind so hell wie im Original.
- Behoben: In dichten Hecken gab es unten Lücken, durch die der helle Hintergrund schien.
- Behoben: Einige Flächen, darunter ein Waldboden, zeigten noch einen alten Stand.
- Beim Update lädt das Setup rund 0,1 GB und rechnet nur, was sich geändert hat.

### v0.3.1

- Neu: Die englische GOG-Fassung wird unterstützt, unter Windows und Linux.
- Neu: Es gibt ein eigenes englisches Setup (LoL3-HD-Mod-Setup-English). Beide Setups nehmen beide Spielfassungen an.
- Behoben: Nach einer neuen Installation brach das Spiel beim ersten Laden mit „No such file or directory [cdcache.lst]“ ab. Vorhandene Installationen repariert der Starter von selbst.
- Behoben: Unter Linux wurden Spieldateien mit anderer Groß- und Kleinschreibung nicht erkannt.
- Absturzberichte nennen die Sprache der Spielfassung.

### v0.3.0

- Alle neuen Texturen stammen aus freiem Material (CC0).
- Laubbäume, Nadelbäume und Efeu sind neu gestaltet: dichter und näher am Original.
- Behoben: Absturz mit bunten Kästchen in der Leiste und verschmierten Bäumen.
- Behoben: schwarzes Bodenfeld bei der Wache in Gladstone.
- Behoben: zugemauerte Durchgänge in den Wäldern.
- Behoben: Effekte wie die lila Wolke in Ruloi gehen auf Breitbild über das ganze Bild.
- Neuer Absturzbericht: Du siehst vorher, was gesendet wird. Ohne deinen Klick wird nichts gesendet.
- Updates laden nur geänderte Pakete und setzen nach einer Unterbrechung fort. Beschädigte Dateien werden repariert.
- Updates sind ab dieser Version digital signiert und werden vor dem Start geprüft.
- Dein PC berechnet die Texturen aus deinem eigenen Original-Spiel.
- Mit F12 wechselst du im Spiel jederzeit zwischen alter und neuer Grafik.

## English

### v0.9.1

- New: F5 saves quickly, F9 loads the quicksave. There is only ever one, and it is listed in the "load" menu. "Saved" appears briefly in the middle of the screen. Switch it off with "QuickSave=0" in LoL3HD.ini.
- New: the autosave now appears in the "load" list as well. Autosaving and normal saves stay as they are.
- New: the mouse speed slider in the game menu (options, miscellaneous) now sets how fast the view turns at the edge of the screen. Middle = as before, left = slower. The mouse pointer keeps its speed.

### v0.8.0

- New: the main menu now fills the whole screen, with painted sides that match the menu picture.
- New: slanted edges of walls, roofs and figures are smoothed, also with the new lighting. Switch it off with "EdgeSmoothing=0" in LoL3HD.ini.
- New: with an item or a stack in your hand, a left click on an occupied slot swaps the two, even stack for stack.
- New: the settings in LoL3HD.ini now have English names. Your values are taken over during the update, the old file is kept as LoL3HD-alt.ini. Old names still work.
- Fixed: pillars that move up and down had a visible gap that moved along with them. This bug is already in the original.
- Fixed: lava walls flickered, and an edge was visible in the sky.
- Fixed: a blue box and white streaks were visible next to portals and glowing effects.
- Fixed: in widescreen a black vertical line sometimes appeared in the right part of the picture.
- Fixed: pieces of hedge floated above a gate, and a wrong picture appeared in a niche.
- Fixed: hard edges in rock and cave walls, a splinter pattern on granite stairs, wood grain on ropes. The timbered wall at the docks is now new as well.
- Nicer: rose hedges have depth between the leaves, a blotchy wall in Draracle's cave has been rebuilt.
- Fixed: some finished quests stayed open in the journal.
- Fixed: after an interrupted update the setup recalculated almost everything. It now continues where it stopped.

### v0.7.0

- New: subtitles for conversations in the game, with adjustable size, colour and background. Switch them on with "Untertitel=1" in LoL3HD.ini. Cutscenes have none.
- New: window mode, switch it on with "Fenster=1" in LoL3HD.ini. Full screen remains the default.
- New: the key settings in the game menu now also accept combinations with Ctrl, Alt and Shift, mouse buttons 4 and 5 and the mouse wheel.
- New: Shift + left click takes or places a whole stack. Switch it off with "StapelBewegen=0" in LoL3HD.ini.
- New: the field of view in widescreen can be set with "Sichtfeld" in LoL3HD.ini, 60 to 88 degrees.
- New: the setup offers "Bug fixes only". The picture then stays as in the original and nothing is upscaled.
- Fixed: the window behind a right click on the spell book was torn apart in widescreen. In the English version it did not open at all.
- Fixed: the new lighting on houses and doors suddenly switched on as you came closer, for example in Gladstone. It is now there from a distance.
- Fixed: on very wide screens the map showed the tools at the edge twice.
- Safer: if an update is interrupted, even several times, the old version is completely restored afterwards. Updates without a valid signature are now simply refused.
- Safer: if the graphics card cannot handle a setting, the game picks a lighter one by itself.
- Safer: reflections and corner shadows are built more simply for NVIDIA drivers. If the graphics driver still crashes, the game leaves both off at the next start by itself.

### v0.6.3

- Fixed: walls changed their look while walking, sometimes smooth, sometimes rough. The new lighting was misaligned in some frames.
- Fixed: new surfaces briefly flashed white when first seen, for example the trickle of water in the sewers.
- Fixed: stained glass windows changed their colour while walking.
- Fixed: some textures were shifted or had blue holes, depending on which way you had come, for example at the large iron gate. This bug is already in the original.
- Fixed: doors had a gap you could see through.
- Fixed: blue streaks in horizontal wall joints, for example in the tavern.
- Fixed: the symbols of active spells moved when the inventory was opened. They now stay at the left edge.

### v0.6.2

- Fixed: vines, trees, fences and other see-through pictures were cut off vertically in some places, a piece was missing depending on where you looked. This affected the whole game and even the original. Switch it off with "GanzeRanken=0" in LoL3HD.ini.
- Fixed: green streaks and holes flashed up in waterfalls, for example to the left of the book in the first area.
- Fixed: some splashes of paint on the walls of the ruined city had almost disappeared.
- Fixed: the glow of lanterns still shone through free-standing trees and bushes.
- New: when started from the icon, the game checks for an update and asks "Download now" or "Skip". Without internet it simply starts. Switch it off with "UpdateSuche=0" in LoL3HD.ini.
- Fixed: lamps flickered so strongly that whole rooms were flashing, above all in the sewers. This also applies without the new lighting. They now flicker gently, adjustable with "Flackern" in LoL3HD.ini.
- Fixed: the glow of lanterns shone through trees, vines and bars and covered the toolbar at the bottom.
- Fixed: the new lighting was too bright around lanterns, above all from close up. The brightness now follows the original more closely.
- Fixed: vines and hedges had cut-off leaves and loose bits at their edges.
- Fixed: a rare crash when moving to another area.

### v0.6.0

- New: new lighting in all areas. Lamps, torches and lanterns really light up walls, floors and furniture, with depth, shine, reflections and soft shadows in corners. The brightness stays as in the original.
- New: ultrawide screens (21:9) are filled completely.
- New: the settings in LoL3HD.ini are explained and checked. A wrong value does no harm, the default is used instead. A guide with examples is on GitHub.
- New: with "Aufloesung" in LoL3HD.ini the game runs faster on weak graphics cards, the picture stays full screen.
- Better: the graphics options in the game can no longer make the picture worse or choose the wrong driver. The brightness slider remains.
- Fixed: six quests and shops of the original could get stuck, for example Sioned, the blue gem and Victoria's shop. The full list is on GitHub.
- Fixed: a crash when pointing at certain signs.
- Fixed: some creatures stood on a dark square with hard edges.
- Fixed: fine gaps between walls are closed again.
- Fixed: a crash when returning to an area you had already visited.
- Your PC calculates the new lighting itself. You can also leave it out in the setup, it costs calculation time and graphics performance.

### v0.4.0

- New: almost 300 walls, floors, rocks, barks and portal world surfaces are now made from real photo scans (CC0). Until now they were only upscaled.
- New: the waterfall, rows of books and stains on the ground have been remade.
- New: two paintings and the picture of the Earth now come from free photographs of the very same picture.
- Better: firs are denser and a richer green, dead conifers in Gladstone are bare again.
- Better: hedges, ivy and vines have depth again. Roses and snowy firs are as bright as in the original.
- Fixed: dense hedges had gaps at the bottom where the bright background showed through.
- Fixed: some surfaces, including a forest floor, still showed an old state.
- The update downloads about 0.1 GB and only recalculates what has changed.

### v0.3.1

- New: the English GOG edition is supported, on Windows and Linux.
- New: there is a separate English setup (LoL3-HD-Mod-Setup-English). Both setups accept both editions of the game.
- Fixed: after a new installation the game stopped on the first load with “No such file or directory [cdcache.lst]”. The launcher repairs existing installations by itself.
- Fixed: on Linux, game files with different upper and lower case were not recognised.
- Crash reports state the language of the game edition.

### v0.3.0

- All new textures come from free material (CC0).
- Broadleaf trees, conifers and ivy have been redone: denser and closer to the original.
- Fixed: crash with coloured boxes in the toolbar and smeared trees.
- Fixed: black patch of ground near the guard in Gladstone.
- Fixed: walled-up passages in the forests.
- Fixed: effects such as the purple cloud in Ruloi now cover the whole widescreen picture.
- New crash report: you see what will be sent first. Nothing is sent without your click.
- Updates only download changed packages and resume after an interruption. Damaged files are repaired.
- From this version on, updates are digitally signed and checked before they run.
- Your PC computes the textures from your own original game.
- Press F12 in the game at any time to switch between old and new graphics.
