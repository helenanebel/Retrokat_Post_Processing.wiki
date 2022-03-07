Verlinkungen zu den rezensierten Werken beziehen sich immer auf andere Datensätze, die sich ebenfalls im Katalog befinden. Für die Verknüpfung sind dabei zwei Schritte notwendig:
- Übergabe der relevanten Informationen über das rezensierte Werk in normierter Form bereits durch die Anpassung des Translators
- Auswertung der Informationen und Formulierung einer Suchanfrage durch das Skript <a href="https://github.com/helenanebel/Retrokat_Post_Processing/blob/master/search_reviewed_publication.py">search_reviewed_publication.py</a>
<p/><p/>Falls Informationen zum rezensierten Werk vorhanden sind, können diese in Form eines Identifiers (ISBN) oder aber in Form von Titel, Autor, Erscheinungsort, Verlag und Erscheinungsjahr vorliegen. In beiden Fällen wird eine Abfrage an die SRU-Schnittstelle des Katalogs K10plus durchgeführt, um Manifestationen des rezenierten Werkes zu finden.
Eine Anfrage mit einer ISBN setzt sich dabei folgendermaßen zusammen:
<p><p/><p/><p/>
http://sru.k10plus.de/opac-de-627?version=1.1&operation=searchRetrieve&query=pica.isb%3D[ISBN]&maximumRecords=10&recordSchema=picaxml