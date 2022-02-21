Workflow im Projekt RetroTheo

Die Vorgehensweise bei der Generierung der Daten stützt sich im Wesentlichen auf ein an der Universitätsbilbiothek Tübingen entwickeltes Framework, das dazu dient, Katalogmetadaten unter Verwendung des quelloffenen Bibliografietools <a href="https://www.zotero.org/">Zotero</a> zu generieren.
Zotero verwendet kleine Javascript-Programme, die sogenannten Translator, um aus dem Seitenquelltext von Webseiten bibliografische Daten zu extrahieren. Diese werden von Zotero generiert und im Format <a href="https://format.gbv.de/csl-json">CSL-JSON</a> zurückgeliefert. Diese werden in der Umgebung des Zotero-Translation-Server innerhalb eines größeren Frameworks gestartet.
Der zotero_harvester der UB Tübingen verwendet einen eigenen Translation Server, der personalisierte Translator verwendet. Das erhaltene CSL-JSON wird angereichert und in MARCXML-Daten umgewandelt.
Die so generierten Daten werden mithilfe der in diesem Projekt enthaltenen, spezifisch für das Retroprojekt entwickelten Python-Skripte nachbearbeitet und angereichert.

Der Workflow bei der Bearbeitung einer Zeitschrift setzt sich aus folgenden Teilschritten zusammen:

1. <a href="https://github.com/helenanebel/Retrokat_Post_Processing/wiki/Machbarkeitspr%C3%BCfung">Machbarkeitsprüfung</a>
2. <a href="https://github.com/helenanebel/Retrokat_Post_Processing/wiki/Translatoranpassung">Translatoranpassung</a>
3. <a href="https://github.com/helenanebel/Retrokat_Post_Processing/wiki/Workflow">Anpassung der zotero_harvester.conf</a>
4. <a href="https://github.com/helenanebel/Retrokat_Post_Processing/wiki/Workflow">Datengenerierung</a>
5. <a href="https://github.com/helenanebel/Retrokat_Post_Processing/wiki/Workflow">Post-Processing</a>
6. <a href="https://github.com/helenanebel/Retrokat_Post_Processing/wiki/Workflow">Einspielen in die Test-Datenbank</a>
7. <a href="https://github.com/helenanebel/Retrokat_Post_Processing/wiki/Workflow">Testen</a>
8. <a href="https://github.com/helenanebel/Retrokat_Post_Processing/wiki/Workflow">Dublettenprüfung</a>
9. <a href="https://github.com/helenanebel/Retrokat_Post_Processing/wiki/Workflow">Einspielen in die Produktivdatenbank</a>
10. <a href="https://github.com/helenanebel/Retrokat_Post_Processing/wiki/Workflow">Nachbearbeitung in der Produktivdatenbank</a>