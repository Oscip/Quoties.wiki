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
Ferien
# 29.04.2025
Sprachaufenthalt
# 06.05.2025
Sprachaufenhalt
# 13.05.2025
Sporttag
# 20.05.2025

Beim Frontend haben wir die UI-Komponenten sowie die Farben angepasst. Dabei haben wir auch Styling-Fehler gefixt. Das grösste Problem, dem wir uns stellen mussten, war, dass die Hintergrundfarbe für die Page nicht vollständig angewendet wurde, es gab also weisse Flächen. Dieses Problem konnten wir jedoch beheben. Ausserdem wurde die Positionierung der Header-Elemente etwas verändert. Zudem wird wahrscheinlich das ganz linke Element im UI-Prototyp nicht übernommen, da es überflüssig ist und keinen Nutzen hat. Zwar wollten wir den Button, der ja eigentlich ein Feature ist, bereits mit dem "dev"-Branch mergen, sind aber zum Schluss gekommen, dass ohne eine "onClick"-Eigenschaft, die die Daten dann auch tatsächlich herholt, das Feature noch nicht fertig ist und daher noch nicht gemergt wird. Wir werden uns im Team noch darüber verständigen, wie die API genau zu implementieren ist, damit im Frontend alles dargestellt werden kann, was nötig ist. Sobald der Button tatsächlich den API-Call macht, können wir dieses Feature in den "dev"-Branch übernehmen.



Im Backend haben wir an der Anbindung verschiedener APIs gearbeitet. Dabei sind einige Probleme aufgetreten, weil viele der ursprünglich ausgewählten Schnittstellen aktuell mit Serverproblemen zu kämpfen haben. Aus diesem Grund mussten wir neue APIs finden und einbinden. Eine davon benötigt leider einen API-Key, was zusätzlichen Aufwand bedeutet hat. Auch die Spring-Boot-Anwendung hat uns vor Herausforderungen gestellt, insbesondere bei der Verbindung zur Datenbank. Nach längerer Fehlersuche konnten wir das Problem schliesslich beheben. Danach haben wir API-Requests abgesetzt, die erhaltenen Antworten in Variablen gespeichert und diese an die Datenbank weitergeleitet. Wir haben unter anderem eine API verwendet, die Zufallswörter liefert, eine zur Definition des Begriffs „API“, eine weitere für passende Zitate und eine Übersetzungs-API. Die Einbindung und Verarbeitung der Daten hat soweit funktioniert, sodass alle Ergebnisse korrekt in der Datenbank gespeichert werden konnten. Da sich durch den Wechsel der APIs auch die gelieferten Daten leicht verändert haben, mussten wir unser Datenmodell anpassen. Teilweise war es notwendig, die Datenbank neu aufzusetzen, um die neuen Anforderungen abzudecken.

# 27.05.2025

Im Backend haben wir daran gearbeitet die Request besser zu Gestalten für das Frontend. Wir haben eine Überprüfung gemacht, die schaut, das alle Werte gegeben sind, da manche API, die wir verwenden, nicht immer die Daten herausgeben. Dazu noch eine SQL Datei & Docker compose file erstellt, damit andere von der Gruppe das Backend auch zum laufen bringen können. Auch noch den Code teilweise kommentiert damit es einfacher ist zu Verstehen.

Der API-Call zum Spring Boot Backend wurde im Frontend vorübergehend auskommentiert, da Fehler den Ablauf störten. Eine Sounddatei wurde ins Frontend integriert, um Nutzerfeedback akustisch zu unterstützen. Der Call wurde angepasst, sodass vor der Ausführung eine Wartezeit von fünf Sekunden eingehalten wird, um den Sound vollständig abzuspielen. Anschliessend wurde der aktuelle Frontend-Stand erfolgreich in den Hauptbranch gemerged. Der nächste Schritt ist die Fehlerbehebung am Backend-Call, um die Anbindung wieder zu aktivieren.

# 03.06.2025
Wir haben Theorie bekommen zu Business-Modelle und hauptsächlich an den gegebenen Aufgaben gearbeitet.

# 08.06.2025

Im Frontend wurde vom "Mike" Branch ein wichtiges Feature in den dev Branch gemerged. Dabei gab es einen Merge-Konflikt, den wir beheben mussten, damit das Frontend problemlos API-Calls über das Backend machen kann. Anschliessend haben wir den "Mike" Branch gelöscht und wieder basierend auf dem neuesten Stand von dev einen neuen "Mike" Branch erstellt, damit man auf diesem Branch nun mit dem neuesten Stand der Applikation weiterhin das Frontend entwickeln kann, für das Mike zuständig ist. Das Feature für das Holen der Daten zur Darstellung im Frontend ist einsatzbereit und in späteren Commits werden auch noch die nötigen UI-Elemente implementiert wo die Daten dargestellt werden.

Im Backend wurde etwas geändert, das eben für den Merge-Konflikt verantwortlich war. Und zwar ist es eine Annotation um die localhost-Adresse des Frontends zuzulassen für Backend-Requests. Ohne diese Annotation warf Next.js trotz funktionierendem Backend sonst weiterhin eine Fehlermeldung auf, welche sich nicht umgingen liess. Ausser dieser Annotation wurde nur noch ein Import hinzugefügt für die Annotation selber.

# 09.06.2025

Im Frontend wurden die ersten grösseren Elemente des UI-Prototyps in die Applikation übernommen, dabei haben wir zuerst die richtige Position der Elemente zuerst mit Platzhalter-Elementen herausgefunden, und dann noch hinzugefügt, dass der Inhalt der Platzhalter durch API-Daten ersetzt wird. Hinzugefügt werden muss noch das gleiche für Englisch und es müssen noch einige kleinere Dinge angepasst werden, wie Fallback-Code, da das Frontend trotz korrekter Implementierung manchmal einen Fehler, wahrscheinlich wegen der API-Daten, aufwirft.

Im Backend haben wir nichts geändert und es werden wahrscheinlich keine grossen Änderungen im Backend mehr folgen.

# 10.06.2025
ÜK

# 11.06.2025

Im Frontend wurde heute nur eine kleine Änderung vorgenommen. Für eine bessere Benutzererfahrung wurde in der unteren Rechten Ecke der Page ein Button mit GitHub-Logo hinzugefügt, um schnell und einfach zum Repository zu kommen. Dieser wurde noch etwas mit kleinen Effekten ausgestattet. Wahrscheinlich sollten wir demnächst den dev branch in den main branch mergen, da wir eine lauffähige Version des Projekts haben.

# 17.06.2025

Im Backend und Frontend gab es Probleme mit den Verknüpfung den übertragen der Daten. Im Backend wurden die Daten richtig in einem JSON geparst und im Frontend wurde es auch richtig angenommen. Es gab auch Probleme mit de Cross-Origin es nicht immer richtig akzeptiert wurde. Nachdem wir es konfiguriert haben, hat es funktioniert. Dann haben wir auch Fehlern bei der responisvnes von bestimmten Komponenten bemerkt, die haben wir dannach auch behoben und sind auch noch an andere Probleme noch daran. Dann sollte es gut genug sein, um in den main zu Mergen.

# 24.06.2025
