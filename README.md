# develoop_landingpage

landingpage für unser schulprojekt

## Namenskonventionen

Damit der Code einheitlich bleibt, halten wir uns an folgende Regeln.

### Grundregeln

**KI NUTZEN:**
nutzt gerne KI aber wenn ihr euren code nicht erklären könnt so helfe mir gott.

- **kebab-case** für alles: nur Kleinbuchstaben, Wörter mit Bindestrich trennen (`hero-title`, nicht `heroTitle` oder `hero_title`).
- **Keine Umlaute, kein ß, keine Leerzeichen** in Datei-, Klassen- oder Variablennamen (`ueber-uns`, nicht `über uns`).
- **Englisch** für Namen im Code (Dateien, IDs, Klassen, Variablen). Texte auf der Seite bleiben Deutsch.
- **Beschreibend statt kurz:** `team-photo` statt `img1`.

### HTML: IDs

- Jede Section bekommt eine ID, die ihren Inhalt beschreibt.
- IDs sind **einmalig** pro Seite.
- Navigationslinks müssen exakt auf die ID zeigen (`href="#about"` → `id="about"`).

| Section       | ID        |
| ------------- | --------- |
| Hero          | `start`   |
| Über uns      | `about`   |
| Unser Projekt | `project` |
| Einladung     | `invite`  |

### Commits

Format: `typ: Beschreibung` (Beschreibung auf Deutsch, im Infinitiv).

| Typ        | Wann                            | Beispiel                                     |
| ---------- | ------------------------------- | -------------------------------------------- |
| `feat`     | neuer Inhalt oder neue Funktion | `feat: Countdown hinzufügen`                 |
| `fix`      | Fehler beheben                  | `fix: Link zur Hero-Section korrigieren`     |
| `style`    | nur Optik / CSS                 | `style: Abstände im Footer anpassen`         |
| `refactor` | Code umbauen, gleiche Funktion  | `refactor: Schriften in Variablen auslagern` |
| `chore`    | Setup, Dateien, Ordner          | `chore: Schriftdateien hinzufügen`           |
| `docs`     | README, Dokumentation           | `docs: Namenskonventionen ergänzen`          |

- Eine Änderung pro Commit.
- Erste Zeile kurz halten (ca. 50 Zeichen). Details bei Bedarf nach einer Leerzeile darunter.
