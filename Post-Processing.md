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
