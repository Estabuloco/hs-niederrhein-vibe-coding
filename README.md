# Workshop: Vibe Coding

Ihr baut heute eine Landingpage für euren eigenen Studiengang. Ohne Programmierkenntnisse, ohne Installation, alles im Browser.

## Was hier liegt

| Datei | Wofür |
|---|---|
| `index.html` | Die Seite. Das ist die Datei, die der Agent ändert. |
| `brief.md` | Die Aufgabe. Zuerst lesen. |
| `content-quelle.md` | Das Inhaltsmaterial. Daraus wählt ihr aus. |
| `plan.md` | Euer Plan. Den schreibt ihr, bevor der Agent loslegt. |
| `absolventenstimmen.md` | Zitate, die der Fachbereich geschickt hat. |
| `AGENTS.md` | Regeln, an die sich der Agent hält. |
| `assets/` | Platzhalterbilder. |

## So läuft es

**1. Repo forken.** Oben rechts **Fork** → **Create fork**. Ihr bekommt eine eigene Kopie unter eurem Namen. Ab jetzt arbeitet ihr nur noch darin — so bleibt euch das Ergebnis nach dem Workshop erhalten.

**2. Codespace starten.** In eurem Fork: grüner Button **Code** → Reiter **Codespaces** → **Create codespace on main**. Dauert ein, zwei Minuten. Danach habt ihr einen Editor im Browser.

**3. Vorschau öffnen.** Im Terminal:

```
python3 -m http.server 8000
```

Es erscheint ein Hinweis mit **Open in Browser**. Draufklicken. Die Seite läuft jetzt in einem zweiten Tab. Den Tab offen lassen — nach jeder Änderung neu laden.

**4. Lesen.** `brief.md`, dann `content-quelle.md`.

**5. Planen.** `plan.md` ausfüllen. Das ist der Teil, der über das Ergebnis entscheidet.

Claude hilft dabei — aber als Fragensteller, nicht als Autor. In claude.ai:

> Ich fülle eine Datei `plan.md` für eine Landingpage aus. Stelle mir nacheinander Fragen, bis du jeden Abschnitt mit meinen Antworten füllen kannst. Eine Frage pro Nachricht. Schlag keine Inhalte vor, die ich nicht genannt habe — frag stattdessen nach. Wenn eine Antwort zu vage ist, um danach zu bauen, sag mir das.

Wenn ihr durch seid:

> Schreib jetzt meine Antworten in der Struktur von `plan.md` auf. Nur das, was ich gesagt habe. Wo etwas fehlt, schreib FEHLT hin statt es auszudenken.

Das Ergebnis in `plan.md` einfügen. Die FEHLT-Stellen füllt ihr selbst.

**6. Sichern, bevor der Agent loslegt.** Im Terminal:

```
git add plan.md
git commit -m "Plan steht"
```

Damit habt ihr einen Punkt, zu dem ihr jederzeit zurückkönnt — egal was der Agent gleich anstellt.

**7. Übergeben — in zwei Stufen.** Copilot-Chat öffnen (Seitenleiste oder Strg+Alt+I), Agent-Modus wählen.

Zuerst das Gerüst:

> Lies `plan.md`, `brief.md` und `content-quelle.md`. Baue in `index.html` zuerst nur das Grundgerüst: alle Abschnitte aus dem Plan in der richtigen Reihenfolge, mit Überschriften und kurzem Platzhaltertext. Lege dabei Typografie, Farben und Abstände fest. Noch keine ausformulierten Inhalte.

Anschauen. Stimmt die Reihenfolge? Trägt die Gestaltung? Das ist die Marketing-Entscheidung — jetzt ist sie noch billig zu ändern.

Dann Abschnitt für Abschnitt:

> Fülle Abschnitt 1 mit dem Inhalt aus `plan.md`. Nur diesen Abschnitt, sonst nichts ändern.

Nach jedem Abschnitt prüfen, dann den nächsten. Das dauert länger als alles auf einmal und ist der Grund, warum am Ende etwas Brauchbares dasteht.

**8. Prüfen.** Vorschau neu laden. Dann die vier Fragen:

- Läuft es überhaupt?
- Stimmt der Inhalt, oder hat der Agent etwas dazuerfunden?
- Ergibt das Ergebnis fachlich Sinn?
- Kann der Agent die Lösung begründen?

**9. Nachschärfen.** Einzelne Änderungen, eine nach der anderen. Nicht fünf Dinge in einem Prompt.

## Ergebnis sichern

Am Ende im Terminal:

```
git add .
git commit -m "Workshop-Ergebnis"
git push
```

Oder über die Seitenleiste: drittes Symbol von oben (**Quellcodeverwaltung**), Nachricht eintippen, **Commit**, dann **Sync Changes**.

Das funktioniert nur in eurem eigenen Fork. Ohne Push bleibt alles im Codespace — und der läuft irgendwann ab.

## Wenn etwas kaputtgeht

Alles ist versioniert. Ihr könnt nichts endgültig zerstören. Wenn eine Änderung das Ergebnis verschlimmert: dem Agenten sagen, dass er sie rückgängig machen soll.

Wenn die Vorschau weiß bleibt: Tab neu laden. Wenn das nicht hilft, im Terminal Strg+C und den Befehl aus Schritt 3 erneut starten.

Wenn der Agent nicht antwortet: Copilot ist auf eurem Konto noch nicht aktiv. Kurz auf github.com/copilot nachsehen.

## Danach

Euer Fork bleibt euch. Ihr könnt jederzeit einen neuen Codespace darauf starten und weiterarbeiten.
