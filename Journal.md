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

Heute hatten wir eine laengere Einheit zur Theorie von Business Modellen. Die Lehrperson zeigte uns verschiedene Muster wie Abo Modell, Freemium und Einmal Kauf. Danach diskutierten wir als Gruppe, welches Modell fuer unsere App überhaupt realistisch ist. Wir haben ein Lean Canvas ausgefuellt und gemerkt, dass unser Nutzenversprechen zwar klar ist, aber die Zahlungsbereitschaft der Nutzer noch unklar bleibt. Ein typisches Problem war, dass viele von uns zuerst zu viele Funktionen in das Modell packen wollten. Wir haben uns am Ende darauf geeinigt, den Kernnutzen sauber zu formulieren und spaeter optionale Teile anzubauen. Parallel dazu haben wir an den Pflichtaufgaben gearbeitet und kleine Fragen direkt im Team geklaert, damit niemand lange blockiert bleibt.

# 08.06.2025

Im Frontend haben wir heute aus dem Mike Branch ein wichtiges Feature in dev gemerged. Beim Zusammenfuehren gab es einen Merge Konflikt, weil im Backend eine kleine Aenderung an der CORS Annotation vorgenommen wurde. Wir haben den Konflikt manuell geloest und dabei gelernt, wie wichtig klare Commit Nachrichten sind. Nach dem Merge haben wir getestet, ob die API Calls vom Frontend wirklich bis ins Backend laufen. Zuerst bekamen wir sporadisch einen Fehlercode 500, weil ein falscher Header gesetzt war. Das Problem liess sich durch eine kurze Anpassung in der Fetch Funktion beheben. Positiv aufgefallen ist, dass unsere neuen Unit Tests direkt Alarm geschlagen haben, sobald etwas nicht stimmte. Anschliessend haben wir den alten Mike Branch geloescht und einen frischen Branch basierend auf dev erstellt, damit Mike weiterhin sauber entwickeln kann. In den naechsten Commits werden die neuen UI Elemente nach und nach eingebaut.

# 09.06.2025

Wir haben die ersten groesseren Elemente aus dem UI Prototyp in die App uebernommen. Zuerst haben wir mit Platzhalter Feldern gearbeitet, um die genaue Position zu finden. Danach ersetzten wir die Platzhalter schrittweise durch echte Daten aus der API. Dabei tauchte ein bekanntes Problem auf: Manche API Antworten haben einzelne Felder leer zurueckgegeben, was im Frontend einen Fehler ausgeloest hat. Wir haben darum einen einfachen Fallback Code eingebaut. Wenn ein Wert leer ist, zeigen wir aktuell einen Standardtext an, damit die Seite nicht abstuerzt. Als naechstes kommt noch die englische Sprache dazu, damit die App wirklich mehrsprachig nutzbar ist. Insgesamt fuehlte sich das Team heute recht produktiv an, weil wir einen sichtbaren Fortschritt im Layout sehen konnten.

# 10.06.2025

Heute fand ein UeK Tag statt. Das heisst wir waren den ganzen Tag in einem überbetrieblichen Kurs und nicht direkt am Projekt. Vormittags ging es um Clean Code Prinzipien, am Nachmittag um Teststrategien. Wir haben Notizen gemacht, weil vieles davon fuer unsere Arbeit mit Spring Boot Tests hilfreich ist. Zwar konnten wir im Code nicht direkt weiterarbeiten, doch das gemeinsame Verstaendnis fuer Qualitaet hat sich verbessert. Kleine Randbemerkung: Einige von uns haben dort bemerkt, dass wir unsere Javadoc Kommentare noch konsequenter pflegen sollten.

# 11.06.2025

Im Frontend haben wir einen kleinen Button mit GitHub Logo unten rechts eingebaut, damit Nutzer schnell zum Repository wechseln koennen. Der Button hat einen leichten Hover Effekt, was die Seite lebendiger macht. Gleichzeitig haben wir einen kurzen Accessibility Check durchgefuehrt. Kontrastwerte sind nun im grünen Bereich und alle Buttons lassen sich mit der Tab Taste erreichen. Wir diskutierten ausserdem, ob dev in main gemerged werden soll, weil wir inzwischen eine lauffaehige Version besitzen. Wir vertagten die Entscheidung noch um eine Woche, da wir vorher alle offenen Bugs schliessen moechten. Ein Code Review im Team hat geholfen, kleinere Stilfragen direkt zu klaeren, zum Beispiel doppelte Imports entfernen oder variablennamen vereinheitlichen.

# 17.06.2025

Heute mussten wir uns gleich mit mehreren Baustellen auseinandersetzen. Im Backend wurde die Antwort zwar korrekt als JSON formatiert, aber im Frontend kam ein TypeError, weil das Objekt an einer Stelle doch null war. Wir bauten eine Pruefung ein, die leere Felder frueh erkennt und eine Warnung in der Konsole zeigt. Ausserdem spielte CORS erneut verrueckt. Obwohl die zulaessige Herkunft konfiguriert war, blockierte der Browser in manchen Szenarien. Nach laengerem Debugging stellten wir fest, dass eine alte Einstellung im Proxy des Frontend Servers noch aktiv war. Nachdem wir diese geloescht hatten, liefen die Calls stabil.

Auf UI Seite fanden wir Fehler bei der Responsivitaet einiger Komponenten. Insbesondere die Karten fuer Wort und Zitat rutschten auf kleineren Bildschirmen auseinander. Mit CSS Grid konnten wir das beheben. Wir haben jetzt ein einfaches Breakpoint System, das die Karten untereinander statt nebeneinander anzeigt, wenn der Platz nicht reicht. Danach liefen alle Tests gruen und wir legten einen internen Termin fest, um spaetestens Ende Woche in main zu mergen.

# 24.06.2025