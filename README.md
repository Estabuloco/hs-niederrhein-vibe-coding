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

**1. Codespace starten.** Grüner Button „Code" → Reiter „Codespaces" → „Create codespace on main". Dauert ein, zwei Minuten. Danach habt ihr einen Editor im Browser.

**2. Vorschau öffnen.** Im Terminal:

```
python3 -m http.server 8000
```

Es erscheint ein Hinweis mit „Open in Browser". Draufklicken. Die Seite läuft jetzt in einem zweiten Tab. Den Tab offen lassen — nach jeder Änderung neu laden.

**3. Lesen.** `brief.md`, dann `content-quelle.md`.

**4. Planen.** `plan.md` ausfüllen. Ohne Agent. Das ist der Teil, der über das Ergebnis entscheidet.

**5. Übergeben.** Copilot-Chat öffnen (Seitenleiste oder Strg+Alt+I), Agent-Modus wählen und sinngemäß schreiben:

> Lies `plan.md`, `brief.md` und `content-quelle.md`. Setze den Plan in `index.html` um.

**6. Prüfen.** Vorschau neu laden. Dann die vier Fragen:

- Läuft es überhaupt?
- Stimmt der Inhalt, oder hat der Agent etwas dazuerfunden?
- Ergibt das Ergebnis fachlich Sinn?
- Kann der Agent erklären, warum er es so gemacht hat?

**7. Nachschärfen.** Einzelne Änderungen, eine nach der anderen. Nicht fünf Dinge in einem Prompt.

## Wenn etwas kaputtgeht

Alles ist versioniert. Ihr könnt nichts endgültig zerstören. Wenn eine Änderung das Ergebnis verschlimmert: dem Agenten sagen, dass er sie rückgängig machen soll.

Wenn die Vorschau weiß bleibt: Tab neu laden. Wenn das nicht hilft, im Terminal Strg+C und den Befehl aus Schritt 2 erneut starten.

## Danach

Das Repo bleibt euch. Ihr könnt jederzeit einen neuen Codespace darauf starten und weiterarbeiten.
