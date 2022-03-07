Die heruntergeladenen Daten werden über verschiedene Skripte angereichert und weiterverarbeitet.
<h2><a href="https://github.com/helenanebel/Retrokat_Post_Processing/blob/master/main.py">main.py</a></h2>
Dieses Skript stößt den gesamten Prozess an und nimmt als Eingabe die ZEDER-ID (Interne Identifikationsnummer) entgegen. 
<br/>
Diese dient als Basis für die Identifikation einer Vielzahl zugehöriger Daten:
<br/>

- die Identifikation der korrekten übergeordneten PPNs

- der zu erschließenden Jahrgänge

- der erlaubten Sprachen

- der auszuschließenden Titel

- der Liste bereits vorhandener Datensätze

- der zusätzlichen JSON-Daten

Das Skript fragt darüber hinaus die oben genannten Daten ab, falls diese noch nicht in den entsprechenden Konfigurationsdateien hinterlegt sind.
Außerdem werden, falls im dafür vorgesehenen Ordner csv-Daten zu der Zeitschrift vorhanden sind, Zuordnungsdateien für die Zuordnung zusätzlicher Links zu einer weiteren Manifestation auf JSTOR generiert.
Falls bei bereits an der Zeitschriften-Online-Ausgabe im Katalog vorhandenen Datensätzen, die über eine SRU-Abfrage gefunden werden, die URLs oder DOIs fehlen, werden zusätzlich Dateien generiert, in denen diese Aufätze und für die Zuordnung relevante Kriterien (Jahr, Band, Ausgabe, Seitenzahl, Autor, DOI falls vorhanden) enthalten sind.
<h2><a href="https://github.com/helenanebel/Retrokat_Post_Processing/blob/master/transform_MARCXML.py">transform_MARCXML.py</a></h2>
Das Skript dient einerseits der Auslese der Datensätze, z.B. über das Verwerfen nicht benötigter Jahrgänge oder doppelter Datensätze. Datensätze, die einzeln nachbearbeitet werden müssen, z.B. weil die Seitenangabe, die Ausgabe oder der Band nicht in arabische Zahlen umgewandelt werden konnte oder Autor*innenangaben über ein Muster als unplausibel oder problematisch erkannt wurden, werden in eine separate Datei gespeichert.
Außerdem finden verschiedene Anreicherungen statt.
Diese sind unter anderem die Ergänzung von <a href="https://github.com/helenanebel/Retrokat_Post_Processing/wiki/Verlinkung-zum-rezensierten-Werk">Verlinkungen zum rezensierten Werk</a> bei Rezensionen oder die Ergänzung einer Default-Sprache bei den Aufsätzen, bei denen die Spracherkennung bei der Datengenerierung fehlgeschlagen ist.
Zusätzlich werden bei Aufsätzen, die auf den Seiten eines Verlages gehostet werden, zusätzlich <a href="https://github.com/helenanebel/Retrokat_Post_Processing/wiki/Erg%C3%A4nzung-von-Links-zu-JSTOR">Links zur Manifestation des Aufsatzes auf JSTOR hinterlegt</a>, falls vorhanden.
Zudem wird bei den bereits im Katalog vorhandenen Datensätzen durch das Skript <a href="https://github.com/helenanebel/Retrokat_Post_Processing/blob/master/add_missing_links.py">add_missing_links.py</a> geprüft, ob diese einen Link enthalten. Andernfalls wird dieser in einer Datei hinterlegt, um die fehlenden Links später zu ergänzen.
Zusätzlich werden bei Aufsatztiteln, die bestimmte Muster enthalten, Rezensionstags erzeugt.
Bei Aufsätzen, die anhand des Titels als mögliche Corrigenda oder Errata identifiziert werden, wird ein Abrufzeichen erzeugt, das die spätere Verknüpfung mit dem Titel, auf den diese sich beziehen, ermöglicht.