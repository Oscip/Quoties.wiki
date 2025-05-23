# 01.04.2025

An diesem Dienstag war der Projektbeginn.
Wir haben uns als Team, Oscar, Mike und Fabian, zusammengeschlossen und im Plenum gemeinsam die Grundidee für unser Projekt entwickelt. Unser Ziel war es, eine Applikation zu erstellen, die dem Nutzer ein zufälliges Zitat („Random Quote“) anzeigt, welches er in eine beliebige Sprache übersetzen kann.

Wir haben das GitHub-Repository mit dem Namen Quoties aufgesetzt und alle nötigen Grundlagen hinzugefügt. Dazu gehören eine kurze Einleitung mit unserer Projektidee und der Aufgabenverteilung sowie ein Projektplan mit passenden Issues.

Die Issues haben wir priorisiert und jeweils mit einer Einschätzung zum Aufwand bzw. zur Grösse versehen, um den Arbeitsprozess effizient zu strukturieren.

 

# 08.04.2025

Heute haben wir unser Konzept etwas geändert. Wir haben uns dazu entschieden, die Applikation nützlicher und alltagstauglicher zu gestalten. Anstatt wie ursprünglich geplant, setzen wir nun auf eine neue Idee:

Die App zeigt dem Benutzer ein zufälliges Wort mit der passenden Erklärung. Zusätzlich wird eine inspirierende oder passende Quote zu diesem Wort angezeigt. Alle Inhalte sollen weiterhin mehrsprachig verfügbar sein.

Für das Backend planen wir ein einfaches Favoriten-System: Wenn einem ein Wort besonders gefällt oder man es nicht vergessen möchte, kann man es als „Favorite“ markieren. Diese markierten Wörter sind dann jederzeit wieder abrufbar.

Wir haben unser Konzept entsprechend umgeschrieben und mit der Umsetzung begonnen. momentan haben wir einen randomiser der noch nicht an eine API angebunden ist, was aber noch kommen mag.
# 15.04.2025
Heute haben wir unsere Arbeit auf GitHub strukturiert und alle Aufgaben als Issues erfasst und priorisiert. So konnten wir systematisch am Projekt weiterarbeiten.

Im Wirtschaftsteil haben wir ein Angebot-Nachfrage-Diagramm, eine SWOT-Analyse und ein Freemium-Payment-Modell ausgearbeitet. Damit haben wir unsere Zielgruppe, Stärken und Marktpotenzial klarer definiert.

Anschliessend haben wir mit dem Backend in Spring Boot begonnen. Die REST-API unterstützt das Speichern von Favoriten, und wir haben sie mit TDD entwickelt, um sauberen, getesteten Code zu garantieren.

Zum Schluss haben wir das Frontend mit CSS Grid gestaltet und erste Layout-Komponenten eingebaut. Die App wirkt dadurch bereits aufgeräumt und benutzerfreundlich.
# 22.04.2025
## Ferien
# 29.04.2025
## Sprachaufenthalt
# 06.05.2025
## Sprachaufenhalt
# 13.05.2025
## Sporttag
# 20.05.2025
Heute haben wir am Backend und Frontend gearbeitet. 

Beim Frontend haben wir die UI-Komponenten angepasst sowie die Farben. Dabei haben wir auch Styling Fehler gefixed. Das grösste Problem, dem wir uns stellen mussten, war dass die Hintergrundfarbe für die Page nicht vollständig angewendet wurden, also es gab weisse Flächen. Dieses Problem schafften wir jedoch zu beheben. Ausserdem wurde die Positionierung von den Header Elementen etwas verändert. Zudem wird wahrscheinlich das ganz linke Element im UI-Prototyp nicht übernommen werden, da es überflüssig ist und keinen Nutzen hat. Zwar wollten wir den Button der ja eigentlich ein Feature ist, bereits mit dem "dev" Branch mergen, sind aber zum Schluss gekommen, dass ohne eine "onClick" Eigenschaft die die Daten dann auch tatsächlich herholt, das Feature noch nicht fertig ist und daher noch nicht gemergt wird. Wir werden uns im Team noch darüber verständigen wie die API genau zu implementieren ist, damit im Frontend alles dargestellt werden kann, was nötig ist. Sobald der Button tatsächlich den API-Call macht können wir dieses Feature in den "dev" Branch tun.

Beim Backend haben wir an der Verknüpfung der APIS gearbeitet, bei dennen es Probleme gab, da die meisten der ausgwählten APIS gerade Momentan Probleme mit ihren Server haben. Deshalb mussten wir neue APIS finden und eines davon erfordert Leider eine API Key. Beim laufen der Sprinboot Applikation gab es viele Probleme mit der Verbindung zur Datenbank, was wir nach einer langen Weile wieder repariert haben. Dann haben wir den APIS Request geschickt und dann ihre Antwort in eine variable gespeichert und dies dann alles in der Datenbank weitergegeben. Dabei haben wir eine Random Generator API verknüpft eine Definition des Wortes API, eine Quote mit dem Wort API und eine Übersetzung API verknüpft und sie dann auch so verwendet das sie funktionieren und dann ihre Ergebnisse zusammen in eine Datenbank gespeichert. Die Datenbank musste auch angepasst werden und teilweise auch von neu erstellt werden, da das Modell neustrukturiert werden musste da wir andere APIS verwendet haben die auch teilweise andere Informationen geben.

# 27.05.2025
# 03.06.2025
# 10.06.2025
# 17.06.2025
# 24.06.2025
