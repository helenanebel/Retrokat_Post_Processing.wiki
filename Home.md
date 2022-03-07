Willkommen auf der Seite des Projektes RetroTheo!

Im Projekt RetroTheo beschäftigen wir uns damit, Artikel aus theologischen bzw. religionswissenschaftlichen Zeitschriften retrospektiv zu erschließen, um diese in der Datenbank Index Theologicus (<a>https://ixtheo.de/</a>) nachzuweisen.
Dabei möchten wir idealerweise die Artikel der Zeitschriften ab dem Beginn ihres Erscheinens erschließen.
Eine kurze Übersicht über unser Vorgehen finden Sie in dieser <a href="https://github.com/helenanebel/Retrokat_Post_Processing/blob/master/RetroTheo.pdf">Präsentation</a>.
Die bereits erstellten Datensätze finden Sie unter dieser <a href="https://sru.k10plus.de/opac-de-627?version=1.1&operation=searchRetrieve&query=pica.exk%3Dixrk+and+pica.exk%3Dzota&maximumRecords=10&recordSchema=picaxml">URL</a>.

<h2>Workflow im Projekt RetroTheo</h2>

Die Vorgehensweise bei der Generierung der Daten stützt sich im Wesentlichen auf ein an der Universitätsbilbiothek Tübingen entwickeltes Framework, das dazu dient, Katalogmetadaten unter Verwendung des quelloffenen Bibliografietools <a href="https://www.zotero.org/">Zotero</a> zu generieren.
Zotero verwendet kleine Javascript-Programme, die sogenannten Translator, um aus dem Seitenquelltext von Webseiten bibliografische Daten zu extrahieren. Diese werden von Zotero generiert und im Format <a href="https://format.gbv.de/csl-json">CSL-JSON</a> zurückgeliefert. Diese werden in der Umgebung des Zotero-Translation-Server innerhalb eines größeren Frameworks gestartet.
Der zotero_harvester der UB Tübingen verwendet einen eigenen Translation Server, der personalisierte Translator verwendet. Das erhaltene CSL-JSON wird angereichert und in MARCXML-Daten umgewandelt.
Die so generierten Daten werden mithilfe der in diesem Projekt enthaltenen, spezifisch für das Retroprojekt entwickelten Python-Skripte nachbearbeitet und angereichert.
<br/>
Der Workflow bei der Bearbeitung einer Zeitschrift setzt sich aus folgenden Teilschritten zusammen:
1. <a href="https://github.com/helenanebel/Retrokat_Post_Processing/wiki/Machbarkeitspr%C3%BCfung">Machbarkeitsprüfung</a>
2. <a href="https://github.com/helenanebel/Retrokat_Post_Processing/wiki/Translatoranpassung">Translatoranpassung</a>
3. <a href="https://github.com/helenanebel/Retrokat_Post_Processing/wiki/Anpassung-der-Konfigurationsdatei">Anpassung der Konfigurationsdatei</a>
4. <a href="https://github.com/helenanebel/Retrokat_Post_Processing/wiki/Datengenerierung">Datengenerierung</a>
5. <a href="https://github.com/helenanebel/Retrokat_Post_Processing/wiki/Post-Processing">Post-Processing</a>
<br/>5.1 <a href="https://github.com/helenanebel/Retrokat_Post_Processing/wiki/Verlinkung-zum-rezensierten-Werk">Verlinkung zum rezensierten Werk</a>
<br/>5.2 <a href="https://github.com/helenanebel/Retrokat_Post_Processing/wiki/Erg%C3%A4nzung-von-Links-zu-JSTOR">Ergänzung von Links zu JSTOR</a>
6. <a href="https://github.com/helenanebel/Retrokat_Post_Processing/wiki/Einspielen-in-die-Test-Datenbank">Einspielen in die Test-Datenbank</a>
7. <a href="https://github.com/helenanebel/Retrokat_Post_Processing/wiki/Testen">Testen</a>
8. <a href="https://github.com/helenanebel/Retrokat_Post_Processing/wiki/Dublettenprüfung">Dublettenprüfung</a>
9. <a href="https://github.com/helenanebel/Retrokat_Post_Processing/wiki/Einspielen-in-die-Produktivdatenbank">Einspielen in die Produktivdatenbank</a>
10. <a href="https://github.com/helenanebel/Retrokat_Post_Processing/wiki/Nachbearbeitung-in-der-Produktivdatenbank">Nachbearbeitung in der Produktivdatenbank</a>