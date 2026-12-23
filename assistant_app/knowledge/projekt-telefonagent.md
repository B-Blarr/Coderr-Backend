---
titel: Nina, Telefon-Sprachagent für ein Hotel
quelle: Projekt Telefon-Sprachagent
---

## Was Nina ist

Nina ist ein Voice-Agent, also ein Telefon-Sprachagent, den Benjamin als eigenes
Projekt gebaut hat. Sie ist die KI-Assistentin an der Rezeption des Hotel
Elmblick, eines fiktiven Familienhotels in Schöningen. Nina ist unter einer
echten Schöninger Telefonnummer erreichbar, nimmt Anrufe auf Deutsch an und
stellt sich dabei als KI-Assistentin vor. Sie beantwortet Fragen zu Zimmern,
Preisen, Frühstück, Anreise und Hausregeln. Außerdem prüft sie, welche Zimmer
für einen gewünschten Zeitraum frei sind und was der Aufenthalt kostet. Passt
ein Zimmer, hält sie eine Buchungsanfrage fest, die das Team anschließend
bestätigt. Direkt über Nina buchen kann man bewusst nicht. Gäste im Haus können
bei ihr einen Weckruf bestellen und sie ruft zur Weckzeit selbst an. Braucht eine Frage einen Menschen, nimmt sie
eine Rückrufbitte auf. Zu Nina gehören inzwischen auch ein Teambereich, eine
Hotelwebsite und ein MCP-Server, über den auch dieser Assistent live Zahlen zu
Ninas Anrufen und zu freien Zimmern abfragt.

Ninas Telefonnummer steht auf der Website des Hotels unter
elmblick.benjaminblarr.de, am Handy lässt sie sich dort direkt antippen. Thema
und Aufbau hat Benjamin selbst gewählt. Der Quelltext liegt öffentlich auf
GitHub unter github.com/B-Blarr/Voice-Agent-Hotel.

## Wie Nina technisch aufgebaut ist

Das Gespräch läuft über ElevenLabs Agents, dort sitzen Spracherkennung,
Sprachmodell und Stimme. Die Anrufe kommen über einen SIP-Trunk von Telnyx.
Nina arbeitet mit Tool-Calling und entscheidet selbst, welches ihrer vier
Werkzeuge sie aufruft. Jedes Werkzeug ist ein Webhook auf Benjamins eigenem
Server, wo n8n-Workflows die Angaben prüfen und in PostgreSQL die freien Zimmer
abfragen oder Anfragen speichern. Doppelbuchungen verhindert PostgreSQL selbst
über eine Ausschlussbedingung auf dem Zeitraum.

Fehlt eine Angabe oder liegt ein Datum in der Vergangenheit, antworten die
Workflows mit Status 200, mit `ok: false` und dem Grund. ElevenLabs würde jeden
HTTP-Fehler als kaputtes Werkzeug werten und Nina erführe nur, dass etwas schiefgegangen
ist. So kann sie beim Anrufer gezielt nachfragen. Echte Ausfälle melden die
Workflows weiterhin als Fehler.

Jede Buchungsanfrage und jede Rückrufbitte geht sofort per E-Mail an das
Hotelteam. Nach jedem Anruf schickt ElevenLabs einen signierten
Post-Call-Webhook, aus dem n8n Dauer, Kosten und Kanal speichert. Was ein Anruf
gebracht hat, ergibt sich per SQL aus den gespeicherten Daten.

Auf dem Server laufen n8n und PostgreSQL in Docker hinter Nginx. Die Datenbank
ist in SQL-Migrationen beschrieben, die bei jeder Änderung in GitHub Actions
auf einer frischen Datenbank getestet werden.

## Wie Nina einen Weckruf aufnimmt

Hotelgäste können einen Weckruf bestellen, bis zu sieben Tage im Voraus. Nina
fragt nach Zimmernummer, Nachname, Tag und Uhrzeit, wiederholt alles und
speichert den Weckruf. Zur Weckzeit ruft sie den Gast selbst an, nur bei
ausländischen Nummern weckt das Team. Möchte ein Gast den Weckruf
ändern oder stornieren, nimmt sie dafür eine Rückrufbitte auf.

Ob ein Zimmer belegt ist, verrät sie nie, denn sie kann nicht prüfen, wer
danach fragt. Nur das Team sieht einen Hinweis, wenn das Zimmer laut Belegung
leer ist. Im Teambereich stehen die Weckrufe in einer eigenen Liste, der
nächste zuerst. Ist die Weckzeit vorbei, wird ein offener Weckruf als
überfällig markiert. Weckzeiten in der Vergangenheit und doppelte Weckrufe
weist die Datenbank selbst ab. Sieben Tage nach der Weckzeit wird der Eintrag
gelöscht.

## Wie Nina einen Gast zur Weckzeit selbst anruft

Jede Minute fragt ein n8n-Workflow die Datenbank, welche Weckrufe fällig sind,
und lässt Nina den Gast über ElevenLabs und Telnyx anrufen. Das übernimmt ein
zweiter Agent mit einem eigenen kurzen Prompt und dem kleineren Modell Claude
Haiku 5.5, denn ein verschlafener Gast braucht nur einen Satz. Reagiert der
Gast, meldet Nina den Weckruf als erledigt. Hebt niemand ab, versucht sie es
nach fünf Minuten noch einmal. Danach bekommt das Team eine E-Mail und weckt
selbst.

Angerufen wird die Nummer, von der der Weckruf bestellt wurde. In einem echten
Hotel würde das Telefon im Zimmer klingeln, das fiktive Hotel hat keins. Gegen
Missbrauch und Kosten gibt es Grenzen: nur deutsche Festnetz- und
Mobilfunknummern, höchstens drei offene Weckrufe je Nummer und zehn Weckanrufe
am Tag. Aus der Tabelle der Weckrufe verschwindet die Nummer, sobald der Gast
wach ist oder das Team übernimmt.

## Der Teambereich für Nina

Die Anfragen, die Nina aufnimmt, bearbeitet das Hotelteam in einem eigenen
Teambereich unter elmblick.benjaminblarr.de/team. Öffentlich ist er nicht, weil
dort Namen und Telefonnummern stehen. Nach der Anmeldung sieht das Team die
offenen Buchungsanfragen und Rückrufbitten, die ältesten zuerst. Anfragen werden
bestätigt oder abgelehnt, Rückrufe als erledigt oder nicht erreicht markiert.
Bestellte Weckrufe stehen in einer eigenen Liste. Ein versehentlicher Klick
lässt sich rückgängig machen. Wünsche wie ein barrierefreies Zimmer oder
getrennte Betten sind hervorgehoben, weil sie entscheiden, welches Zimmer passt.

Der Teambereich ist Benjamins erstes Projekt mit React. Gebaut ist er mit
TypeScript, Vite, React Router und Tailwind CSS, bedienbar ab 320 Pixel Breite
und mit der Tastatur. Tests mit Vitest prüfen die Oberfläche. Dahinter steht
eine API mit dem Django REST Framework, bei der sich das Team über ein
Sitzungscookie mit CSRF-Schutz anmeldet. Die API greift mit einer eigenen
Datenbankrolle auf PostgreSQL zu. Sie darf Anfragen, Rückrufbitten, Weckrufe und
Anrufe lesen, ändern aber nur den Status. Fehler aus API und Oberfläche meldet
Sentry, gespeichert in der EU und ohne persönliche Daten.

## Die Hotelwebsite zu Nina

Neben dem Telefon hat das Hotel Elmblick eine öffentliche Website unter
elmblick.benjaminblarr.de. Gäste sehen dort Zimmer und Preise, suchen freie
Zimmer für ihre Reisedaten und schicken eine Anfrage. Die landet wie eine
Anfrage aus einem Anruf per E-Mail und im Teambereich beim Team. Unten auf
jeder Seite stehen Ninas Telefonnummer und ein Knopf zum Anrufen.

Die Website fragt dieselbe Datenbankfunktion ab wie Nina. Telefon und Website
nennen deshalb nie unterschiedliche Preise oder freie Zimmer. Sie gehört zur
selben React-App wie der Teambereich, hat aber eine eigene Datenbankrolle, die
neue Anfragen anlegen, aber keine einzige lesen darf. Gegen automatisierte
Anfragen schützen eine Grenze von fünf Anfragen pro Stunde und ein verstecktes
Feld, ganz ohne Captcha. Die Website setzt keine Cookies, verzichtet auf
Tracking und besteht die Prüfung auf Barrierefreiheit mit axe-core auf allen
Seiten ohne Befund. Dass das Hotel fiktiv ist und eine Anfrage keine Buchung
wird, steht auf der Seite selbst.

## Der MCP-Server zu Nina

Zu Nina gehört ein MCP-Server nach dem Model Context Protocol, über den Claude
Fragen zu ihren Anrufen beantwortet, etwa wie die Anrufe der Woche gelaufen sind
und was noch offen ist. Benjamin nutzt ihn in claude.ai, Claude Desktop und
Claude Code. Der Server bietet vier Werkzeuge, die nur lesen: Zahlen zu Anrufen,
Minuten, Kosten und Bewertungen, eine Liste einzelner Anrufe, die offenen
Anfragen, Rückrufbitten und Weckrufe sowie freie Zimmer und Preise über dieselbe
Datenbankfunktion, die Nina am Telefon nutzt.

Gebaut ist er mit dem offiziellen MCP Python SDK. Er liest mit einer eigenen
Datenbankrolle, die Zahlen, Daten und Status lesen darf, aber keinen Namen,
keine Telefonnummer und keinen Wunsch eines Gastes. PostgreSQL vergibt das
Leserecht Spalte für Spalte, und jede Verbindung ist zusätzlich nur lesend
geöffnet. Ein Test prüft, dass keine Antwort persönliche Daten enthält.

## Wie dieser Assistent live Zahlen zu Nina abfragt

Ninas MCP-Server läuft auf zwei Wegen. Auf Benjamins Rechner starten ihn Claude
Desktop und Claude Code direkt, die Datenbank erreicht er dann über einen
SSH-Tunnel. Auf Benjamins eigenem Server läuft er zusätzlich in einem eigenen
Container hinter HTTPS und lässt dort nur herein, wer einen gültigen Token hat.
Dieser Assistent hat einen festen geheimen Token: Fragt jemand, wie viele
Anrufe Nina hatte oder ob im
Hotel Elmblick ein Zimmer frei ist, darf Claude zwei der Werkzeuge aufrufen
und antwortet mit Live-Zahlen aus Ninas Testbetrieb. Die offenen Anfragen
bleiben für Besucher gesperrt, weil darin die Reisedaten echter Anfragen
stehen. Benjamin selbst meldet sich dort über OAuth an und sieht dann alle vier
Werkzeuge.

## Wie Benjamin sich über OAuth bei Ninas MCP-Server anmeldet

Damit claude.ai, Claude Desktop und Claude Code Ninas MCP-Server direkt im Netz
nutzen können, hat der Server eine Anmeldung über OAuth. Ohne Token antwortet
er mit 401 und nennt dabei die Adresse seiner Anmeldung. Claude findet sie so
von selbst, registriert sich als Client (Dynamic Client Registration) und
öffnet eine Anmeldeseite auf Benjamins Server. Nach seinem Passwort bekommt
Claude einen Token und erneuert ihn danach selbst. Es gibt genau ein Konto,
Benjamins eigenes.

Die OAuth-Endpunkte kommen aus dem MCP Python SDK. Clients, Codes und Tokens
liegen in PostgreSQL, Codes und Tokens nur als SHA-256-Hash, und zwar unter
einer eigenen Datenbankrolle, die nur ihr eigenes Schema erreicht und keine
Zeile ändern kann. Das Passwort steht auf dem Server nur als scrypt-Hash. PKCE
ist Pflicht, und als Rücksprungadresse sind nur die von Claude erlaubt. Nach
fünf falschen Passwörtern von einer Adresse ist die Anmeldung 15 Minuten
gesperrt. Ein Refresh-Token wird bei jeder Nutzung ersetzt, und wer einen alten
noch einmal benutzt, beendet damit die ganze Verbindung. Eine
Sicherheitsprüfung vor dem Start fand unter anderem, dass viele gleichzeitige
Rateversuche die Sperre umgehen konnten. Das ist behoben und mit Tests
abgesichert.

## Wie Nina ein Telefongespräch führt

Nina rechnet Angaben wie "nächsten Freitag" in ein genaues Datum um und liest es
zur Bestätigung vor. Bevor sie etwas speichert, wiederholt sie die
Telefonnummer Ziffer für Ziffer. Eine Buchung bestätigt sie nie und eine
Rückrufzeit verspricht sie auch nicht. Scheitert ein Werkzeug, sagt sie das dem
Anrufer ehrlich. Vor jedem Werkzeugaufruf sagt sie einen kurzen Satz, damit der
Anrufer während der Abfrage keine Stille hört. Kurze Einwürfe wie ein "mhm" und
Gespräche im Hintergrund unterbrechen sie nicht. Beginnt jemand, Kartendaten
vorzulesen, unterbricht sie höflich.

Sie legt erst auf, wenn sich auch der Anrufer verabschiedet hat oder 30
Sekunden Stille waren. Ein Anruf dauert höchstens acht Minuten und für die
Kosten gilt eine feste Monatsgrenze.

## Wie Nina abgesichert ist und was mit den Daten der Anrufer passiert

Von außen erreichbar sind nur die Webhooks. Ninas Werkzeuge verlangen einen
eigenen Schlüssel, den das Sprachmodell selbst nie zu sehen bekommt. Der
Post-Call-Webhook ist mit einer Signatur gesichert, die n8n nachrechnet. Die
Oberfläche von n8n ist von außen gar nicht zu sehen. Die Workflows arbeiten mit
einer eigenen Datenbankrolle. Sie darf Zimmer und Belegung lesen und neue
Anfragen und Weckrufe anlegen. Ändern kann sie nur fällige Weckrufe und das
nur über eigene Datenbankfunktionen. Löschen kann sie nur über
eine nächtliche Aufräumfunktion, die ausschließlich Daten nach Ablauf der
Löschfrist entfernt. Wer den Schlüssel stehlen würde, könnte also höchstens
Anfragen und Weckrufe hinzufügen oder einen gerade laufenden Weckruf beenden.

Versucht ein Anrufer, Nina mit Anweisungen aus ihrer Rolle zu holen, beendet ein
Schutzfilter von ElevenLabs das Gespräch. Weitere Filter blockieren anstößige
oder gewalttätige Antworten.

Tonaufnahmen werden nicht gespeichert. Die Nummer des Anrufers landet nur dann
in der Datenbank, wenn Nina ihn wecken oder das Team ihn zurückrufen soll. Die
Gesprächsprotokolle samt Rufnummer löscht ElevenLabs nach 30 Tagen.
Anfragen mit Namen und Telefonnummern werden ebenfalls nach 30 Tagen gelöscht,
Weckrufe sieben Tage nach der Weckzeit und die übrigen Anrufdaten nach 90 Tagen.
Die E-Mails an das Team bleiben im Postfach.

## Wie Nina getestet wird

Nina wird auf mehreren Ebenen geprüft. Das Gesprächsverhalten prüfen zehn
feste Tests in ElevenLabs, bevor eine Änderung live geht. Drei prüfen, mit
welchen Angaben Nina ihre Werkzeuge aufruft, vier prüfen einzelne Antworten und
drei spielen mit einem simulierten Anrufer ein ganzes Gespräch durch. Geprüft
wird etwa, ob sie einen falschen Wochentag bemerkt, Preise genau aus dem
Werkzeug übernimmt, ehrlich bleibt, wenn das Speichern scheitert, und nicht
verrät, wer in einem Zimmer wohnt.

Die Datenbank prüfen SQL-Tests, die bei jeder Änderung in GitHub Actions auf
einer frischen Datenbank laufen. Sie rechnen freie Zimmer und Preise nach und
versuchen Doppelbuchungen. Außerdem prüfen sie, ob das Ergebnis eines Anrufs
richtig abgeleitet wird, was die Datenbankrollen dürfen und ob die Löschfristen
greifen.

Die API hinter Teambereich und Hotelwebsite prüfen Tests mit pytest,
ebenfalls in GitHub Actions und gegen eine echte PostgreSQL-Datenbank mit genau
den Rechten der Datenbankrolle des Teambereichs. Sie prüfen unter anderem, dass
ohne Anmeldung nichts zu sehen ist, dass sich nur der Status ändern lässt, dass
Anmeldung und Änderungen ein CSRF-Token brauchen und dass wiederholte
Fehlanmeldungen gebremst werden. Zusätzlich durchsucht die Pipeline die gesamte
Git-Historie nach versehentlich eingecheckten Zugangsdaten.

Im laufenden Betrieb bewertet ElevenLabs außerdem jeden echten Anruf nach drei
festen Kriterien, und ein wöchentlicher Bericht zeigt die Anrufe, die nicht
bestanden haben.

## Wie Ninas Qualität im laufenden Betrieb geprüft wird

Die zehn Gesprächstests prüfen Nina, bevor eine Änderung live geht. Danach
bewertet ElevenLabs jeden echten Anruf nach dem Gespräch anhand von drei
Kriterien: Wurde das Anliegen des Anrufers beantwortet oder an das Team
weitergegeben? Stammen freie Zimmer und Gesamtpreise für bestimmte Daten aus
einem Werkzeugergebnis und hat Nina sie richtig wiedergegeben? Hat der Anrufer
die wichtigen Angaben bestätigt, bevor etwas gespeichert wurde, also etwa seine
Telefonnummer oder bei einem Weckruf Zimmer, Tag und Uhrzeit?

Die Bewertung kommt mit dem Post-Call-Webhook und wird zu jedem Anruf
gespeichert. Jeden Montagmorgen schickt ein n8n-Workflow dem Team einen
Wochenbericht mit den Zahlen der letzten sieben Tage und allen Anrufen, die
nicht bestanden haben. So ein Anruf wird im Protokoll nachgelesen, dann wird
der Prompt oder die Wissensbasis korrigiert und aus dem Fall wird ein neuer
Test.

Die Kriterien sind bewusst positiv formuliert, weil der Bewerter in den
Agent-Tests verneinte Kriterien falsch gelesen hat.

## Wie Benjamin das Sprachmodell für Nina ausgewählt hat

Das Sprachmodell hinter Nina hat Benjamin mit sieben Gesprächstests
ausgewählt, also festen Tests in ElevenLabs zu Werkzeugaufrufen, einzelnen
Antworten und ganzen Gesprächen. Jeden Test hat er fünfmal pro Modell laufen
lassen und so drei Claude-Modelle verglichen.

Sonnet 5.5 hat alle 35 Läufe bestanden, Haiku 5.5 kam auf 32 und Sonnet 5 auf
28. Sonnet 5 war vor der Zimmerabfrage mit etwa 0,9 Sekunden am schnellsten,
hat aber einen Samstag als Freitag akzeptiert. Haiku 5.5 ist beim Sprachmodell
etwa zwanzigmal günstiger, hat dem simulierten Anrufer aber immer wieder
erzählt, es dürfe die Webadresse des Hotels nicht nennen. Nina läuft deshalb
auf Sonnet 5.5. Die rund 3,3 Sekunden bis zur Zimmerabfrage überbrückt sie mit
einem kurzen Satz.

## Was ein Anruf bei Nina kostet und wie Benjamin die Tests bewertet

Ein echter Anruf von 88 Sekunden hat etwa 13 US-Cent gekostet. Davon entfiel
nur ein kleiner Teil auf das Sprachmodell, den größeren Teil machen Stimme und
Telefonie aus. Bei wenigen Anrufen liegt der Unterschied zwischen den Modellen
deshalb bei etwa einem Dollar im Monat. Für ein Hotel mit Hunderten Anrufen im
Monat wäre Haiku nach einer Anpassung des Prompts eine Überlegung wert.

Drei der ersten Fehlschläge in den Tests gingen auf den Bewerter zurück, der
einmal den Artikel "ein" als Zimmeranzahl gelesen hat. Seitdem liest Benjamin
jeden fehlgeschlagenen Lauf selbst, bevor er ihn zählt. Die Kriterien formuliert
er so, dass sie sich nicht missverstehen lassen.
