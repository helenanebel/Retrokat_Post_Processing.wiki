Die Konfigurationsdatei <a href="https://github.com/helenanebel/Retrokat_Post_Processing/blob/master/zotero_harvester.conf">zotero_harvester.conf</a> dient der Datengenerierung und der spezifischen Datenanreicherung durch den zotero_harvester auf Zeitschriftenebene. Zusätzlich werden einige globale Parameter definiert.
Die Konfigurationsdatei enthält für jede Zeitschrift einen spezifischen Abschnitt.
<br/>
Konfiguration des zotero_harvesters über folgende Parameter:
- zotero_type = CRAWL
  der zotero_harvester übernimmt ausgehend von der Einstiegsseite alle URLs aus den gefundenen Seiten, die dem regulären Ausdruck   
  zotero_crawl_url_regex entsprechen

- zotero_url
  URL zur Einstiegsseite

- zotero_crawl_url_regex
  regulärer Ausdruck, der definiert, welchen Links der Zotero-Harvester folgt

- zotero_max_crawl_depth
  Anzahl der Links, gerechnet ab der Einstiegsseite, denen der Zotero-Harvester folgt

- zotero_extraction_regex
  regulärer Ausdruck, der definiert, welche Webseiten an den Zotero-Translation-Server übergeben werden

- zotero_update_window
  zweckentfremdeter Parameter, der der Kennzeichnung der aktuell für die Datengenerierung relevanten Zeitschriften dient

<br/>
Anreicherungen, die vorgenommen werden, sind z.B.

- zotero_type = CRAWL

- Hinzufügen der Zeitschriften-PPN zur Verknüpfung mit der übergeordneten Aufnahme

- Hinzufügen des Zeitschriftentitels und der ISSN

- Kennzeichnung von Rezensionen anhand eines regulären Ausdruckes, der auf den Titel matcht

- Hinzufügen einer Sondersammelgebiets-Kennzeichnung

- Einschränkung der Zulässigen Sprachen & Ermittlungsmethode, mit der die Sprache des Artikels bestimmt wird (von Zotero übernommene Daten oder Spracherkennung)

- Definition von Titeln, für die keine Daten generiert werden

Nach der Anpassung der Konfigurationsdatei findet die <a href="https://github.com/helenanebel/Retrokat_Post_Processing/wiki/Datengenerierung">Datengenerierung</a> statt.