Nachdem die Konfigurationsdatei angepasst wurde, wird der Parameter zotero_update_window verwendet, um mit Hilfe des Skriptes <a href="https://github.com/helenanebel/Retrokat_Post_Processing/blob/master/create_bash_script.py">create_bash_script.py</a> eine Reihe von BASH-Befehlen zu generieren, die zum Starten des Zotero-Harvesters dienen.
<br/>
- zotero_update_window = 111
  Das Skript generiert einen Standard-BASH-Befehl, durch den der Zotero-Harvester eine gesamte Zeitschrift herunterlädt
- zotero_update_window = 222
  Das Skript generiert einen BASH-Befehl für jede einzelne Aufsatz-URL, die in einer JSON-Datei für die Zeitschrift hinterlegt wurde, und wartet jeweils, bis der letzte Befehl abgeschlossen wurde (im normalen Verfahren läuft die Verarbeitung teilweise parallel)
- zotero_update_window = 333
  Das Skript generiert einen BASH-Befehl für jede einzelne Aufsatz-URL und fügt nach einer bestimmten Anzahl von Aufsätzen eine Wartezeit hinzu (relevant für Domains, die automatisierte Zugriffe blockieren)
</br>
Ein beispielhafter Befehl sieht so aus:
<br/>
nohup /usr/local/bin/zotero_harvester "--min-log-level=DEBUG" "--force-downloads" "--output-directory=/home/hnebel/[Name des Output-Ordners]" "--output-filename=[Name der Output-Datei]" "--config-overrides=skip_online_first_articles_unconditionally=true" "/usr/local/var/lib/tuelib/zotero-enhancement-maps/zotero_harvester.conf" "JOURNAL" "[Name des Abschnitts in der Konfigurationsdatei]"  &> [Name der Ausgabedatei für den Debug-Output des Zotero-Harvesters];
<br/>
Nach der Generierung der Daten wird geprüft, ob alle Datensätze erfolgreich erstellt wurden. Falls das der Fall ist, werden die Daten heruntergeladen.
