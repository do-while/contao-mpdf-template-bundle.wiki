# contao-mpdf-template-bundle

**Mit der mpdf-template Erweiterung können Sie die PDF-Ausgabe im Artikel (Syndikation) mit einer PDF-Vorlagedatei gestalten. Verwendet wird in dieser Erweiterung die Bibliothek mPDF**


Mit der Erweiterung mpdf-template kann eine gespeicherte PDF-Datei als Layoutvorlage für die PDF-Ausgabe dienen. Die Vorlage muss im Format **PDF Specification 1.4** vorliegen. Die Vorlage kann eine oder mehrere Seiten enthalten, die der Reihenfolge nach in die Ausgabe übernommen werden. Werden mehr Seiten ausgegeben, als in der Vorlage vorhanden sind, wiederholt sich die letzte Seite bis zum Ende der Ausgabe. Ab Version 1.2 ist die Vorlagen-PDF optional.

Ab Version 1.3 kann der **Dateiname des Downloads** als GET-Parameter `&t=foo` in der URL mit angegeben werden. Dazu kann beispielsweise das Template `mod_article.html5` angepasst werden.


### Installation
Installieren Sie die Erweiterung einfach mit dem **Contao Manager** oder auf der Kommandozeile mit dem **Composer**:

`composer require do-while/contao-mpdf-template-bundle`



### Einstellungen
Die Vorgaben werden in der "Startpunkt einer Webseite" gemacht und gelten auf allen Seiten unterhalb dieses Startpunkts. So ist es möglich sprachen- oder domainabhängig verschiedene PDF-Layouts zu verwenden. Abhängig vom Layout können die Ränder der Textausgabe eingestellt werden, damit nicht Kopf- oder Fußbereich der Vorlage von den Artikeln überschrieben werden.

Die Seitenorientierung oder eigene Fonts sind in der Config-Datei einzustellen. Es gibt mehrere Möglichkeiten, die hier in mit höchster Priorität beginnend aufgelistet sind:

* Eigene Einstellungen in app/config/config.yml (in der Yaml-Syntax)
* Eigene Konfiguration in files/tcpdf.php
* Im Contao-Core-Verzeichnis config/tcpdf.php (bis Contao 4.6)
* Im TCPDF-Bundle in config/tcpdf.php (ab Contao 4.7)
* Als Fallback bringt mpdf-template eine config/tcpdf.php mit

Die letzten 3 Dateien werden ggf. bei einem Paket-Update überschrieben, sind also nicht updatesicher!



### HTML/CSS-Unterstützung
Die HTML- und CSS-Unterstüzung von mPDF ist in manchen Punkten eingeschränkt. Genauere Informationen finden Sie in der [mPDF-Dokumentation](https://mpdf.github.io/css-stylesheets/introduction.html)


Ab Version 1.2 können weitere eigene CSS-Dateien eingefügt werden. Die Auswahl erfolgt in den Einstellungen im Startpunkt.


### Ausgabe-CSS hinzufügen
Für die Ausgabe bindet die Erweiterung eine eigene CSS in /files/mpdf.css ein, die in den Einstellungen auch deaktiviert werden kann. Mit den CSS-Anweisungen muss man ggf. probieren, da nicht alle Feinheiten von mPDF unterstützt werden.


___
Softleister - 2020-01-21

Die Erweiterung basiert auf dem Modul mPDF, siehe (https://github.com/mpdf/mpdf)