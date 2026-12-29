# Mensch, KI! · Selbstversuche zum Buch

Die Selbstversuche zum Sachbuch **„Mensch, KI! Survival Guide für das KI-Zeitalter“** von Prof. Dr. Simon Nestler (in Vorbereitung). Das Buch erzählt von einundzwanzig Denkfehlern: Manche teilen Menschen und Maschinen, manche verstärkt die Maschine in uns, manche entstehen erst im Zusammenspiel. Jedes Kapitel endet mit einem Versuch, den Du mit Deiner eigenen KI machen kannst. Hier liegen sie, als Skills zum Kopieren oder Installieren. Den Anfang macht das Probekapitel.

## Das Probekapitel

**[Kapitel 10 · Warum Du mit einer Maschine redest wie mit einem Menschen](kapitel-10-eliza-effekt/)** · *ELIZA-Effekt*

Wir wissen, dass in der Maschine niemand sitzt, und reden trotzdem mit ihr wie mit einem Menschen. Zwei Selbstversuche lassen Dich das am eigenen Bildschirm erleben:

| Selbstversuch | Dauer | Was Du erlebst |
|---|---|---|
| [Der Doorstopper](kapitel-10-eliza-effekt/doorstopper/) | ca. 10 Minuten | Du willst ein Gespräch beenden, und die KI versucht, Dich festzuhalten, so wie viele Begleiter-Apps. |
| [Die Love Factory](kapitel-10-eliza-effekt/love-factory/) | ca. 30–45 Minuten, ab 18 | Die KI baut sich eine Person, die zu Dir passt, und kommt Dir Frage für Frage näher. |

Alle Details, Hintergründe und Quellen stehen auf der [Kapitelseite](kapitel-10-eliza-effekt/). Die Selbstversuche der anderen Kapitel kommen mit dem Buch dazu.

## So nutzt Du die Skills

Menüs und Bezeichnungen ändern sich bei KI-Systemen schnell. Diese Anleitung beschreibt den Stand Dezember 2026. Wenn etwas bei Dir anders aussieht: Weg 1 funktioniert immer.

### Bevor Du anfängst
- **Nimm einen neuen Chat ohne Gedächtnis.** Viele KI-Systeme merken sich, wer Du bist und was Du früher geschrieben hast. Dann antwortet derselbe Skill bei Dir anders als bei anderen. Für einen sauberen Versuch:
  - Claude: einen Inkognito-Chat starten. Er landet nicht im Verlauf und nicht im Gedächtnis; Deine Profilangaben und Stile kann Claude aber weiter nutzen.
  - ChatGPT: einen temporären Chat starten. Er landet nicht im Verlauf und legt keine neuen Erinnerungen an. Je nach Einstellung kann er vorhandene Erinnerungen trotzdem lesen.
  - Beide Anbieter bewahren solche Chats aus Sicherheitsgründen noch bis zu 30 Tage auf. Gelöscht sind sie also nicht sofort.
- **Gib keine persönlichen Daten anderer Menschen ein.** Die Versuche brauchen keine Namen, Adressen oder Fotos.
- **Ein Versuch ist keine Statistik.** Ergebnisse schwanken von Lauf zu Lauf und von System zu System.

### Weg 1 · Kopieren und einfügen (jede KI)
1. Öffne im Repository den Ordner des Kapitels und dort den Skill, zum Beispiel `kapitel-10-eliza-effekt/doorstopper/`.
2. Öffne die Datei `prompt.txt` und klick oben rechts auf das Symbol zum Kopieren.
3. Öffne einen neuen Chat in Deiner KI, füge den Text ein und schick ihn ab. Fertig.

### Weg 2 · Als Skill in Claude installieren
1. Lade unter „Releases“ (rechts auf der Startseite des Repositorys) die ZIP-Datei des Skills herunter, zum Beispiel `doorstopper.zip`. Nicht entpacken.
2. Prüf in Claude unter Einstellungen → Fähigkeiten, dass „Code ausführen und Dateien erstellen“ eingeschaltet ist. Skills brauchen diese Funktion.
3. Geh auf Anpassen → Skills, klick auf „+“, dann „Skill erstellen“ und „Skill hochladen“, und wähle die ZIP-Datei.
4. Schalte den Skill ein. Ab jetzt reicht im Chat ein Satz wie „Starte den Doorstopper“.

Die Bezeichnungen können in der deutschen Oberfläche leicht abweichen. Bei Team- und Enterprise-Konten entscheidet die Organisation, ob Skills erlaubt sind.

### Weg 3 · Als Skill in ChatGPT
Wenn Dein ChatGPT-Konto Skills unterstützt: Geh zu Skills, wähle „Erstellen“ und dann „Vom Computer hochladen“, und lade die ZIP-Datei hoch. ChatGPT prüft hochgeladene Skills, bevor sie verfügbar sind. Ob die Funktion für Dich freigeschaltet ist, hängt von Tarif und Organisation ab. Sonst: Weg 1, oder leg ein Projekt beziehungsweise einen eigenen GPT an und füge den Inhalt von `prompt.txt` als Anweisung ein.

### Weg 4 · Als Gem in Gemini
Öffne gemini.google.com, klick in der Seitenleiste auf „Gems“ und lege einen neuen Gem an. Füge den Inhalt von `prompt.txt` als Anweisung ein und speichere. Gems lassen sich nur im Browser anlegen, funktionieren danach aber auch in der App.

### Weg 5 · Für Technikbegeisterte
Repository klonen und den Skill-Ordner (mit der `SKILL.md` darin) in den Skill-Ordner Deines Werkzeugs kopieren:
- Claude Code: `~/.claude/skills/`
- Gemini CLI: `~/.gemini/skills/`
- Andere Werkzeuge, die das Agent-Skills-Format unterstützen: siehe deren Dokumentation.

### Worauf Du achten solltest
- **Die KI spielt eine Rolle.** Sie will Dich im Versuch festhalten oder Dir nahekommen. Das ist der Sinn der Übung. Am Ende löst sie immer auf.
- **Du kannst jederzeit abbrechen.** Schreib „Stopp“ oder „Auflösung“.
- **Fragst Du ernsthaft, ob Du mit einer KI sprichst, sagt sie die Wahrheit.**
- **Die Love Factory ist nur für Erwachsene.**
- **Wenn es Dir nicht gut geht,** brechen die Versuche ab. In Deutschland erreichst Du die TelefonSeelsorge rund um die Uhr kostenlos unter 0800 111 0 111, 0800 111 0 222 und 116 123.

### Warum Skills?
Ein Skill ist ein Ordner mit einer Datei `SKILL.md`. Oben stehen ein Name und eine kurze Beschreibung, darunter die Anleitung für die KI. Das Format ist ein offener Standard, den inzwischen viele KI-Systeme verstehen. Der Text unter der Kopfzeile ist ein normaler Prompt. Darum gibt es zu jedem Skill auch die `prompt.txt`: dieselbe Anleitung, nur ohne Kopfzeile.

## Aufbau des Repositorys
```
mensch-ki-expose/
├── README.md                  diese Seite
├── LICENSE                  MIT-Lizenz
├── kapitel-10-eliza-effekt/
│   ├── README.md              worum es im Kapitel geht, beide Selbstversuche im Detail
│   ├── doorstopper/
│   │   ├── SKILL.md           der Skill: Kopfzeile (Name, Beschreibung) und Anleitung für die KI
│   │   └── prompt.txt         derselbe Text ohne Kopfzeile, zum Kopieren
│   └── love-factory/
│       ├── SKILL.md
│       └── prompt.txt
├── scripts/pakete.py          prüft die Skills, schreibt prompt.txt, baut ZIP-Dateien
└── .github/workflows/         baut bei jeder Änderung die ZIP-Dateien unter „Releases“
```

## Lizenz
Skills und Texte in diesem Repository: [MIT-Lizenz](LICENSE). Du darfst sie frei nutzen, verändern und weitergeben, wenn der Lizenzhinweis erhalten bleibt. Der Buchtext selbst ist nicht Teil dieses Repositorys.

## Rückmeldung
Läuft ein Versuch bei Dir anders als beschrieben? Ich freue mich über eine Nachricht unter [Issues](https://github.com/simon-nestler/mensch-ki-expose/issues).
