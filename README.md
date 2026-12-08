# develoop_landingpage
landingpage für unser schulprojekt

## Namenskonventionen

Damit der Code einheitlich bleibt, halten wir uns an folgende Regeln.

### Grundregeln

- **kebab-case** für alles: nur Kleinbuchstaben, Wörter mit Bindestrich trennen (`hero-title`, nicht `heroTitle` oder `hero_title`).
- **Keine Umlaute, kein ß, keine Leerzeichen** in Datei-, Klassen- oder Variablennamen (`ueber-uns`, nicht `über uns`).
- **Englisch** für Namen im Code (Dateien, IDs, Klassen, Variablen). Texte auf der Seite bleiben Deutsch.
- **Beschreibend statt kurz:** `team-photo` statt `img1`.

### Ordner & Dateien

```
css/        Stylesheets
fonts/      Schriftdateien
images/     Bilder & Icons
js/         JavaScript (falls nötig)
```

| Was | Beispiel |
|---|---|
| CSS-Datei | `style.css`, `fonts.css` |
| JS-Datei | `countdown.js`, `slider.js` |
| Bild | `team-photo.jpg`, `project-preview.png` |
| Icon | `icon-arrow.svg`, `icon-mail.svg` |
| Logo | `logo.svg`, `logo-white.svg` |

Schriftdateien behalten ihren Originalnamen (z. B. `Figtree-VariableFont_wght.ttf`).

### HTML: IDs

- Jede Section bekommt eine ID, die ihren Inhalt beschreibt.
- IDs sind **einmalig** pro Seite.
- Navigationslinks müssen exakt auf die ID zeigen (`href="#about"` → `id="about"`).

| Section | ID |
|---|---|
| Hero | `start` |
| Über uns | `about` |
| Unser Projekt | `project` |
| Einladung | `invite` |

### HTML/CSS: Klassen

Klassen beschreiben, **was** ein Element ist, nicht wie es aussieht:
`button-primary` statt `blue-button`.

Für Teile eines Bausteins nutzen wir eine einfache **BEM**-Schreibweise:

| Teil | Schreibweise | Beispiel |
|---|---|---|
| Block | `block` | `.countdown` |
| Element im Block | `block__element` | `.countdown__number` |
| Variante | `block--variante` | `.button--secondary` |

```html
<div class="countdown">
  <span class="countdown__number">12</span>
  <span class="countdown__label">Tage</span>
</div>
```

Zum Stylen nutzen wir Klassen, nicht IDs. IDs sind für Sprungziele und JavaScript da.

### CSS-Variablen

Variablen stehen gesammelt in `:root` in `style.css`, gruppiert mit Kommentaren (`/* FARBEN */`, `/* SCHRIFTEN */` usw.).

| Gruppe | Schema | Beispiel |
|---|---|---|
| Farben | `--farbname` | `--cyan`, `--dunkelblau` |
| Verläufe | `--gradient-richtung` | `--gradient-diagonal` |
| Schriften | `--font-rolle` | `--font-headline`, `--font-text` |
| Abstände | `--space-größe` | `--space-s`, `--space-m`, `--space-l` |

### JavaScript

| Was | Schreibweise | Beispiel |
|---|---|---|
| Variablen & Funktionen | camelCase | `eventDate`, `updateCountdown()` |
| Konstanten | UPPER_SNAKE_CASE | `EVENT_DATE` |

Funktionen beginnen mit einem Verb: `showSlide()`, `startCountdown()`.

### Commits

Format: `typ: Beschreibung` (Beschreibung auf Deutsch, im Infinitiv).

| Typ | Wann | Beispiel |
|---|---|---|
| `feat` | neuer Inhalt oder neue Funktion | `feat: Countdown hinzufügen` |
| `fix` | Fehler beheben | `fix: Link zur Hero-Section korrigieren` |
| `style` | nur Optik / CSS | `style: Abstände im Footer anpassen` |
| `refactor` | Code umbauen, gleiche Funktion | `refactor: Schriften in Variablen auslagern` |
| `chore` | Setup, Dateien, Ordner | `chore: Schriftdateien hinzufügen` |
| `docs` | README, Dokumentation | `docs: Namenskonventionen ergänzen` |

- Eine Änderung pro Commit.
- Erste Zeile kurz halten (ca. 50 Zeichen). Details bei Bedarf nach einer Leerzeile darunter.
