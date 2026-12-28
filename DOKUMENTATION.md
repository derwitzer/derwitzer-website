# Dokumentation: derwitzer-website

Stand: 1. Oktober 2026. Die Analyse bezieht sich auf Commit `016526a`; spätere Änderungen stehen im [Änderungsprotokoll](#änderungsprotokoll).

## Überblick

Das Repository enthält die persönliche Website von Thomas Witzer unter <https://der-witzer.at/>. Sie stellt die Bereiche Podcast, Bier, Coding und Content Creation vor.

| Eigenschaft | Wert |
| --- | --- |
| Generator | [Hugo](https://gohugo.io/) (statische Website, extended-Variante) |
| Theme | [Blowfish](https://blowfish.page/) v3.15.0, eingebunden als Git-Submodul; benötigt Hugo 0.170.0 bis 0.173.1 |
| Sprache | nur Deutsch (`de`) |
| Startseite | Blowfish-Layout `profile` (Autorenbild, Headline, Bio, Social Links) |
| Cookie-Consent | [Klaro](https://klaro.org/), lokal ausgeliefert |
| Webanalyse | Google Analytics 4 (`G-JXLW1D20TW`), über Klaro gesteuert |
| Redaktion | [Front Matter CMS](https://frontmatter.codes/) (VS-Code-Erweiterung) |
| Remote | `git@github.com:derwitzer/derwitzer-website.git`, Branch `main` |

Ein Build erzeugt 32 Seiten und 20 statische Dateien. Eine README, ein Deployment-Skript oder eine CI-Konfiguration gibt es im Repository nicht; wie die Seite auf den Server kommt, ist hier nicht festgehalten.

## Verzeichnisstruktur

```
derwitzer-website/
├── archetypes/default.md        Vorlage für neue Inhalte (TOML-Front-Matter, draft = true)
├── config/_default/             Hugo- und Theme-Konfiguration
│   ├── hugo.toml                Basis: baseURL, Sprache, Taxonomien, Sitemap, Outputs
│   ├── languages.de.toml        Seitentitel, Autor, Bio, Social Links
│   ├── menus.de.toml            Haupt- und Footer-Menü
│   ├── params.toml              Blowfish-Optionen (Farbschema, Layouts, Anzeige)
│   ├── markup.toml              Goldmark, Syntax-Highlighting, Inhaltsverzeichnis
│   └── module.toml              leer
├── assets/css/custom.css        eigenes CSS, wird vom Theme automatisch eingebunden
├── assets/icons/                zusätzliche Icons (Font Awesome Free 6.5.2, CC BY 4.0), überall per Name nutzbar
├── content/                     Seiteninhalte (siehe unten)
├── layouts/partials/            eigene Erweiterungen des Themes
│   ├── extend-head.html         lädt Klaro und bindet analytics.html ein
│   ├── analytics.html           Google-Analytics-Snippet
│   └── extend-footer.html       öffnet den Klaro-Dialog über den Footer-Link
├── static/
│   ├── images/coding/           4 Illustrationen (PNG) für die Coding-Seite
│   ├── images/podcast/          4 Podcast-Logos (JPG)
│   └── klaro/                   klaro.js (236 KB) und config.js
├── themes/blowfish/             Git-Submodul (74 MB)
├── .frontmatter/, frontmatter.json   Konfiguration und Datenbank von Front Matter CMS
├── .vscode/settings.json        leere Markdown-Einstellungen
├── public/                      Build-Ausgabe (von Git ignoriert)
└── resources/                   Hugo-Cache (von Git ignoriert)
```

## Inhalte

Alle Seiten sind Abschnitts-Seiten (`_index.md`) mit dem Layout `simple`; nur der Blog nutzt das Listen-Layout des Themes, damit künftige Beiträge dort automatisch erscheinen. Einzelne Artikel oder Blogbeiträge existieren noch nicht.

| Pfad | Menüeintrag | Umfang | Zustand |
| --- | --- | --- | --- |
| `content/podcasts/` | Podcast | ca. 700 Wörter | ausgearbeitet: Hopfologie (aktiv), Gabelbissen, Sprechgröstl, Nerdklärt, Gach und Guad (eingestellt) |
| `content/coder/` | Coder | ca. 500 Wörter | ausgearbeitet: Werdegang seit 1994, aktueller Stack, Projektidee Podcasting mit Hugo |
| `content/cc/` | Content Creator | ca. 150 Wörter | Kurztexte zu Portrait-Fotografie, Video, Audio |
| `content/cc/gallerie/` | – | Hinweis „im Aufbau“ | Dummy-Seite |
| `content/bier/` | Bier Sommelier | Lead, Hinweis „im Aufbau“, vier Abschnitte mit Platzhaltertext | Dummy-Seite |
| `content/blog/` | Blog | Lead, Hinweis „im Aufbau“ | Dummy-Seite, noch ohne Beiträge |
| `content/about/` | Über mich | 1 Satz als Lead, Hinweis „im Aufbau“, Kacheln (`feature-grid`) zu den vier Bereichen | Dummy-Seite |
| `content/impressum/` | Impressum (Footer) | Name, Ort, E-Mail; übrige Abschnitte Platzhalter | Dummy-Seite, rechtlich unvollständig |
| `content/datenschutz/` | Datenschutz (Footer) | ca. 4.500 Wörter | vollständig, Stand 4. Januar 2026, erstellt mit datenschutz-generator.de |

Die Seiten Podcast und Coding nutzen die Blowfish-Shortcodes `lead`, `badge`, `figure` und `alert` sowie eingebettetes HTML für das Bild-Text-Layout. Das funktioniert, weil in `markup.toml` `unsafe = true` gesetzt ist. Beide Seiten verwenden dafür die eigene Klasse `media-row` (siehe [Eigenes CSS](#eigenes-css)).

## Eigenes CSS

Blowfish liefert ein vorkompiliertes Stylesheet aus, das nur die Tailwind-Klassen enthält, die das Theme selbst verwendet. Klassen wie `gap-6`, `w-32`, `md:w-40` oder `mb-[10px]` existieren darin nicht und bleiben in eigenen Inhalten wirkungslos. Eigene Gestaltung gehört deshalb in `assets/css/custom.css`; das Theme hängt diese Datei automatisch an sein CSS-Bundle an.

**`.media-row`** setzt ein Bild neben einen Text:

- ab 768 px Breite nebeneinander, Bild 10 rem breit, Text füllt den Rest; darunter untereinander, Bild 8 rem breit
- die Reihenfolge im Markdown bestimmt, ob das Bild links oder rechts steht
- Bilder erhalten abgerundete Ecken; die Parameter `class` und `figureClass` am `figure`-Shortcode sind nicht nötig (`figureClass` kennt Blowfish ohnehin nicht)

```markdown
## Überschrift {{< badge >}}Hinweis{{< /badge >}} {#anker}
<div class="media-row">
{{< figure src="/images/coding/beispiel.png" alt="Beschreibung" >}}

Ein Absatz Text.
</div>
```

Dabei gilt:

- Zwischen Shortcode und Text muss eine Leerzeile stehen, sonst landet das Bild im Absatz.
- Mehrere Absätze kommen in ein eigenes `<div>` (mit Leerzeile nach `<div>` und vor `</div>`), damit sie eine gemeinsame Spalte bilden. Ein Beispiel steht im Abschnitt „Aktuelle Projekte“ der Coding-Seite.
- Auch nach dem öffnenden `<div class="media-row">` braucht ein direkt folgender Text eine Leerzeile, sonst wird er nicht als Markdown-Absatz gerendert.
- Überschriften mit Shortcode bekommen eine feste Anker-ID (`{#anker}`), weil Hugo sonst den Shortcode-Platzhalter in die ID schreibt.

**Einblenden der Grafiken**: Bilder in einer `.media-row` werden beim Scrollen eingeblendet (Fade-in, leicht von unten). Ein kleines Skript in `layouts/partials/extend-head.html` setzt die Klasse `reveal-ready` auf `<html>`, ein zweites in `layouts/partials/extend-footer.html` markiert jedes Bild mit `is-visible`, sobald es in den sichtbaren Bereich kommt. Ohne JavaScript und bei der Systemeinstellung „Bewegung reduzieren“ erscheinen die Bilder sofort und ohne Animation. Dauer und Bewegung stehen am Ende von `custom.css`.

**Badges in Überschriften** stehen durch eine zweite Regel neben dem Überschriftentext statt in einer eigenen Zeile. Die Regel gilt für alle Seiten.

## Konfiguration

**Navigation** (`menus.de.toml`)

- Hauptmenü: Podcast, Bier Sommelier, Coder, Content Creator, Blog, Über mich
- Footer: Impressum, Datenschutz, Cookie Einstellungen (`/#cookie-settings`)

**Theme** (`params.toml`)

- Farbschema `github`, helles Design als Standard, Umschalter im Footer, kein automatischer Wechsel
- Suche aktiv (auch über ⌘K / Strg+K), Header-Layout `floating` (schwebende Glas-Leiste, seit Blowfish v3)
- Artikel zeigen Datum, Lesezeit und Wortanzahl; Autor, Breadcrumbs, Inhaltsverzeichnis, Taxonomien, Views und Likes sind aus
- Listen gruppieren nach Jahr; "Neueste Beiträge" auf der Startseite ist aus
- Firebase, Fathom, Umami, Seline, Buy Me a Coffee und AdSense sind nicht konfiguriert

**Hugo** (`hugo.toml`)

- `robots.txt` und Sitemap werden erzeugt, Startseite zusätzlich als RSS und JSON (für die Suche)
- Taxonomien: `tags`, `categories`, `authors`, `series` (noch ohne Einträge)
- Entwürfe und zukünftige Beiträge werden nicht gebaut

**Autor** (`languages.de.toml`)

- Name, Headline und Bio für die Startseite; Avatar wird von GitHub geladen
- Links: Bluesky, GitHub, Instagram, LinkedIn, Mastodon

## Cookie-Consent und Analytics

Der Ablauf ist so gedacht:

1. `extend-head.html` lädt `/klaro/config.js` und `/klaro/klaro.js` und bindet `analytics.html` ein.
2. `analytics.html` enthält zwei getrennte `<script type="text/plain" data-type="application/javascript" data-name="google-analytics">`-Tags: eines lädt `gtag.js` über `data-src`, das andere enthält die Konfiguration. Klaro sucht Elemente über `data-name` und setzt nach Einwilligung `type` und `src` aus den `data-`Attributen.
3. `static/klaro/config.js` definiert einen Dienst (`google-analytics`, Zweck `statistics`, nicht erforderlich, standardmäßig aus). Die Einwilligung liegt 365 Tage im Cookie `klaro`.
4. `extend-footer.html` fängt Klicks auf Links ab, die auf `cookie-settings` enden, und öffnet den Klaro-Dialog.

## Arbeiten mit dem Projekt

```bash
# Klonen inklusive Theme
git clone --recurse-submodules git@github.com:derwitzer/derwitzer-website.git

# Theme nachträglich holen
git submodule update --init

# Lokale Vorschau unter http://localhost:1313
hugo server

# Produktions-Build nach public/
hugo
```

Neue Inhalte lassen sich mit `hugo new content <pfad>.md` oder über Front Matter CMS in VS Code anlegen. Bilder liegen unter `static/images/` und werden in den Inhalten als `/images/...` referenziert.

## Veröffentlichung (GitHub Actions)

Der Workflow `.github/workflows/build.yml` läuft bei jedem Push auf `main` und lässt sich im Tab „Actions“ über „Run workflow“ auch von Hand starten. Er hat zwei Jobs:

1. **build**: baut die Seite mit Hugo extended (Version in `HUGO_VERSION`) und legt `public/` 7 Tage als Artefakt ab.
2. **deploy**: läuft nur nach erfolgreichem Build und lädt `public/` per SFTP (`lftp mirror`) auf den Server. Der Job läuft in der GitHub-Umgebung `production`. GitHub legt sie beim ersten Lauf an, sie kann unter Settings → Environments auch vorher angelegt und z. B. mit einer Freigabe geschützt werden.

Zugangsdaten stehen nicht im Workflow, sondern unter Settings → Secrets and variables → Actions (Repository) oder in der Umgebung `production`:

| Name | Art | Pflicht | Inhalt |
| --- | --- | --- | --- |
| `SFTP_HOST` | Secret | ja | Servername, z. B. `sftp.example.at` |
| `SFTP_USER` | Secret | ja | Benutzername |
| `SFTP_PRIVATE_KEY` | Secret | eines von beiden | privater SSH-Schlüssel (kompletter Inhalt inkl. `-----BEGIN …`-Zeilen), empfohlen |
| `SFTP_PASSWORD` | Secret | eines von beiden | Passwort, falls der Hoster keine Schlüssel erlaubt; ist beides gesetzt, wird der Schlüssel verwendet |
| `SFTP_KNOWN_HOSTS` | Secret | ja | Host-Key des Servers, damit keine fremde Gegenstelle die Daten erhält (siehe unten) |
| `SFTP_REMOTE_DIR` | Variable | ja | Zielverzeichnis auf dem Server, z. B. `html` oder `/var/www/der-witzer.at` |
| `SFTP_PORT` | Variable | nein | Standard `22` |
| `SFTP_DELETE` | Variable | nein | `true` löscht auf dem Server Dateien, die nicht mehr zur Seite gehören; Standard: nichts löschen |

Host-Key ermitteln (einmalig, lokal; Port ggf. anpassen) und die Ausgabe vollständig als `SFTP_KNOWN_HOSTS` eintragen:

```bash
ssh-keyscan -p 22 sftp.example.at
```

Den angezeigten Fingerabdruck (`ssh-keyscan … | ssh-keygen -lf -`) am besten mit dem Wert aus der Verwaltungsoberfläche des Hosters vergleichen.

Hinweise:

- Ein eigener Schlüssel nur für das Deployment ist sinnvoll: `ssh-keygen -t ed25519 -f deploy_key -C github-deploy -N ""`; `deploy_key.pub` beim Hoster hinterlegen, den Inhalt von `deploy_key` als Secret.
- **Vor dem ersten Lauf mit `SFTP_DELETE = true` prüfen, dass `SFTP_REMOTE_DIR` wirklich das Webverzeichnis ist.** Alles darin, was nicht zur Seite gehört, wird gelöscht. Ausgenommen sind `.htaccess` und `.well-known/` (z. B. Let's-Encrypt-Prüfdateien). Die Pfade `/`, `.` und `~` lehnt der Workflow ab.
- Ohne `SFTP_DELETE` bleiben alte Dateien liegen, etwa die früheren Bereiche `coding/` und `fotografie/` (siehe Auffälligkeit 9).
- `.DS_Store`-Dateien werden nicht hochgeladen.
- Läufe werden nacheinander abgearbeitet; ein laufender Upload wird nicht abgebrochen.
- Fehlt ein Pflichtwert, bricht der Job mit einer Meldung ab, die die fehlenden Namen nennt.

## Historie

| Datum | Commit | Inhalt |
| --- | --- | --- |
| 02.01.2026 | `a21016f`, `95a2f5f` | Projektstart, Grundgerüst |
| 04.01.2026 | `8574f23` | Datenschutz, Cookie-Banner, neue `_index.md`-Dateien |
| 18.08.2026 | `8349050`, `5da6e4d` | Umstrukturierung, erste Inhalte, Formatierung |
| 29.08.2026 | `016526a` | weitere Inhalte |

## Änderungsprotokoll

### 28. Dezember 2026: Deployment per SFTP

Wunsch: Der Workflow soll die gebaute Seite per SFTP veröffentlichen. Die Zugangsdaten sollen in GitHub verwaltet werden und nicht im Workflow stehen.

Änderungen:

| Datei | Änderung |
| --- | --- |
| `.github/workflows/build.yml` | neuer Job `deploy` (nach `build`, Umgebung `production`); Upload mit `lftp mirror` über SFTP; Zugangsdaten aus Secrets und Variablen; Prüfung auf fehlende Werte und gefährliche Zielpfade; Host-Key-Prüfung über `SFTP_KNOWN_HOSTS`; Workflow umbenannt in „Hugo-Build und Deploy“; laufende Läufe werden nicht mehr abgebrochen |
| `DOKUMENTATION.md` | neuer Abschnitt „Veröffentlichung (GitHub Actions)“, dieser Eintrag |

Geprüft wurden die Skripte des Jobs lokal in einem Ubuntu-24.04-Container gegen einen SFTP-Testserver (Docker), mit dem echten Build-Ergebnis:

- Anmeldung mit Schlüssel: ok
- Anmeldung mit Passwort: ok
- falsches Passwort: Abbruch
- falscher Host-Key: Abbruch mit „Host key verification failed“
- `SFTP_DELETE = true`: alte Datei gelöscht, `.htaccess` und `.well-known/` erhalten
- ohne `SFTP_DELETE`: alte Datei bleibt
- `.DS_Store`: wird nicht hochgeladen
- fehlende Secrets: Abbruch mit Liste der fehlenden Namen
- Zielpfad `/`: Abbruch

Der Workflow selbst lief noch nicht auf GitHub, und es wurde noch nicht gegen den echten Server getestet.

### 28. Dezember 2026: Schwebender Header und Kacheln auf „Über mich“

Wunsch: zwei neue Funktionen von Blowfish v3 nutzen.

Änderungen:

| Datei | Änderung |
| --- | --- |
| `config/_default/params.toml` | `header.layout` von `basic` auf `floating`; `mobileMenuStyle` als auskommentierte Option ergänzt |
| `content/about/_index.md` | Linkliste unter „Was ich mache“ durch `feature-grid` mit vier Kacheln ersetzt (2 Spalten, Überschriften als `h3`) |
| `assets/icons/microphone.svg`, `beer-mug-empty.svg`, `camera.svg` | neu: Icons für die Kacheln aus Font Awesome Free 6.5.2, mit `fill="currentColor"` wie die Theme-Icons; der Lizenzkommentar ist enthalten |
| `DOKUMENTATION.md` | Projektstruktur, Inhalte, Konfiguration und dieser Eintrag |

Hinweise:

- Die Kachel-Links sind feste Pfade (`/podcasts/` usw.), weil `ref` innerhalb eines Shortcode-Parameters nicht funktioniert. Wird ein Bereich umbenannt, muss der Pfad hier mit angepasst werden.
- Der schwebende Header liegt fixiert über der Seite; das Theme setzt darunter einen Abstandshalter, damit kein Inhalt verdeckt wird.
- Für weitere Kacheln eigene Icons einfach als SVG in `assets/icons/` ablegen und per Dateiname (ohne `.svg`) angeben.

Geprüft: Build ohne Fehler und Warnungen; die vier Kacheln mit Titel, Icon und Link sind im HTML, alle Zielseiten existieren; der Header wird mit dem Floating-Markup gerendert; alle benötigten CSS-Klassen sind im CSS-Bundle des Themes enthalten. Eine Sichtprüfung im Browser steht noch aus.

### 28. Dezember 2026: Update auf Blowfish v3.15.0

Ausgangslage: Mit dem lokal installierten Hugo 0.173.1 brach der Build ab, weil Blowfish v2.95.0 `.Site.LanguageCode` verwendet, das Hugo entfernt hat. Blowfish v3.15.0 unterstützt Hugo 0.170.0 bis 0.173.1 und ist laut Release-Notes rückwärtskompatibel zu v2.

Änderungen:

| Datei | Änderung |
| --- | --- |
| `themes/blowfish` | Submodul von v2.95.0 auf v3.15.0 (`329a0e8`) |
| `.github/workflows/build.yml` | `HUGO_VERSION` von 0.154.5 auf 0.173.1 |
| `config/_default/params.toml` | `article.showCategoryOnly` entfernt (in v3 ohne Wirkung), dafür `showCategories` und `showTags` wie in der Vorlage von v3; bei `showTaxonomies = false` ändert sich nichts |
| `content/cc/_index.md` | `title = "Content Creator"` ergänzt, `Layout` → `layout`, Überschrift `# Content Creator` aus dem Text entfernt (kommt jetzt aus dem Titel) |
| `content/datenschutz/_index.md` | `title = "Datenschutzerklärung"` ergänzt, `Layout` → `layout`, Überschrift aus dem Text entfernt; der übrige Text ist unverändert |
| `DOKUMENTATION.md` | Übersicht, Auffälligkeiten 3 und 7 und dieser Eintrag |

Geprüft:

- Build mit Hugo 0.173.1 ohne Fehler und Warnungen, auch mit `--logLevel info` keine Deprecation-Meldungen; gleiche 32 Seiten wie mit v2.
- Eigenes CSS, Fade-in-Skripte, Klaro, Cookie-Link, Bilder und Badges erscheinen im HTML unverändert.
- Eigene Vorlagen (`layouts/partials/`) und Konfiguration verwenden keine veralteten Hugo-Funktionen; `languages.de.toml` nutzt bereits `locale`, `hugo.toml` bereits `[pagination]`.
- `hugo --printUnusedTemplates` meldet `_default/simple.html` als ungenutzt. Das ist ein Fehlalarm: Alle Seiten mit `layout = "simple"` werden nachweislich mit dieser Vorlage gebaut.

Eine Sichtprüfung im Browser steht noch aus. Die neuen Funktionen von v3 sind nicht aktiviert, die Seite sollte also aussehen wie bisher.

### 28. Dezember 2026: GitHub Action für den Build

Wunsch: Bei jedem neuen Stand auf `main` soll die Seite automatisch gebaut werden.

Änderungen:

| Datei | Änderung |
| --- | --- |
| `.github/workflows/build.yml` | neu: baut die Seite bei jedem Push auf `main` (auch manuell über „Run workflow“ startbar), mit Blowfish-Submodule; das Ergebnis (`public/`) liegt 7 Tage als Artefakt im Actions-Lauf |
| `DOKUMENTATION.md` | dieser Eintrag |

Hugo ist im Workflow auf Version 0.154.5 (extended) festgelegt. Blowfish v2.95.0 unterstützt Hugo 0.141 bis 0.154. Mit Hugo 0.173.1 bricht der Build ab, weil das Theme `.Site.LanguageCode` verwendet, das Hugo entfernt hat. Wer das Theme aktualisiert, sollte `HUGO_VERSION` im Workflow mit anpassen. Lokal geprüft: Build mit 0.154.5 fehlerfrei, mit 0.173.1 Abbruch. Der Workflow selbst lief noch nicht auf GitHub.

*Erledigt am 28. Dezember 2026:* Der Workflow veröffentlicht die Seite jetzt auch (siehe Eintrag „Deployment per SFTP“).

### 11. November 2026: Grafiken einblenden

Wunsch: Die Grafiken auf den Seiten Podcast und Coding sollen mit einer kleinen Animation erscheinen statt sofort.

Änderungen:

| Datei | Änderung |
| --- | --- |
| `assets/css/custom.css` | neu: Regeln für das Einblenden von `.media-row > figure` (Deckkraft, Verschiebung um 1,5 rem, 0,7 s) |
| `layouts/partials/extend-head.html` | Inline-Skript setzt die Klasse `reveal-ready`, wenn der Browser `IntersectionObserver` kennt |
| `layouts/partials/extend-footer.html` | Inline-Skript beobachtet die Bilder und setzt `is-visible`, sobald 15 % eines Bildes sichtbar sind |
| `DOKUMENTATION.md` | Abschnitt „Eigenes CSS“ und dieser Eintrag ergänzt |

Inhalte sind unverändert. Geprüft wurde der Hugo-Build (Skripte im HTML, Regeln im CSS-Bundle); eine Sichtprüfung im Browser steht noch aus.

### 1. Oktober 2026: Formatierung der Coding-Seite

Ausgangslage: Die Bilder der Coding-Seite hatten keine feste Breite und erschienen je Abschnitt unterschiedlich groß, zwischen Bild und Text fehlte der Abstand, und im letzten Abschnitt lag das Bild innerhalb des Textabsatzes.

Ursachen:

- Der Parameter `figureClass` wird vom `figure`-Shortcode ignoriert.
- Die Klassen `gap-6`, `w-32` und `md:w-40` fehlen im CSS des Themes.
- Im Abschnitt „Aktuelle Projekte“ fehlte die Leerzeile vor dem Bild.

Änderungen:

| Datei | Änderung |
| --- | --- |
| `assets/css/custom.css` | neu: Klasse `.media-row` für das Bild-Text-Layout; Regel, die Badges in Überschriften in die Zeile setzt |
| `content/coder/_index.md` | Wrapper-Klassen durch `media-row` ersetzt |
| `content/coder/_index.md` | wirkungslose Parameter `figureClass` und `class="rounded-lg"` entfernt (die Rundung kommt jetzt aus dem CSS) |
| `content/coder/_index.md` | „Aktuelle Projekte“: Leerzeile vor dem Bild ergänzt, Text in zwei Absätze getrennt und in ein `<div>` gefasst |
| `content/coder/_index.md` | feste Anker-IDs: `#anfaenge`, `#web-aera`, `#aktuell`, `#projekte` (vorher z. B. `#die-anfänge-hahahugoshortcode11s1hbhb`) |
| `DOKUMENTATION.md` | neu angelegt, Abschnitte „Eigenes CSS“ und „Änderungsprotokoll“ ergänzt |

Der Text der Seite ist unverändert. Geprüft wurde das erzeugte HTML und das CSS-Bundle; eine Sichtprüfung im Browser steht noch aus.

Auswirkung auf andere Seiten: Die Badge-Regel wirkt auch auf der Podcast-Seite.

### 1. Oktober 2026: Abstände auf der Podcast-Seite

Ausgangslage: Zwischen Bild und Text fehlte der Abstand. Sichtbar war das nur bei links stehenden Bildern (Hopfologie, Nerdklärt), weil der linksbündige Text dort direkt an der Bildkante beginnt; bei rechts stehenden Bildern verdeckte der Flattersatz den Fehler. Außerdem waren die Logos unterschiedlich groß (300 bzw. 384 px).

Ursachen:

- Die Klassen `gap-6`, `mb-[10px]`, `mt-[10px]`, `md:mb-0`, `md:mr-[10px]` und `md:ml-[10px]` fehlen im CSS des Themes.
- Der Parameter `figureClass` wird vom `figure`-Shortcode ignoriert, die Logos erschienen in Originalgröße.
- Im Abschnitt „Gach und Guad“ fehlte die Leerzeile nach dem öffnenden `<div>`, der Text wurde nicht als Absatz gerendert.

Änderungen:

| Datei | Änderung |
| --- | --- |
| `content/podcasts/_index.md` | Wrapper-Klassen in vier Abschnitten durch `media-row` ersetzt |
| `content/podcasts/_index.md` | innere `<div class="shrink-0 …">` um die Bilder entfernt |
| `content/podcasts/_index.md` | wirkungslose Parameter `figureClass` und `class="rounded-lg"` entfernt |
| `content/podcasts/_index.md` | „Gach und Guad“: Leerzeile nach dem öffnenden `<div>` ergänzt |
| `content/podcasts/_index.md` | feste Anker-IDs: `#hopfologie`, `#gabelbissen`, `#sprechgroestl`, `#nerdklaert`, `#gach-und-guad` |
| `DOKUMENTATION.md` | Abschnitte „Inhalte“, „Eigenes CSS“ und „Auffälligkeiten“ angepasst, dieser Eintrag ergänzt |

Der Text der Seite ist unverändert, `assets/css/custom.css` ebenfalls. Sichtbare Folge: Der Abstand zwischen Bild und Text beträgt jetzt 1,5 rem, und alle Logos sind einheitlich 10 rem (160 px) breit, mobil 8 rem – also kleiner als zuvor. Geprüft wurde das erzeugte HTML; eine Sichtprüfung im Browser steht noch aus.

### 1. Oktober 2026: Dummy-Seiten für leere Menüpunkte

Ausgangslage: Bier, Blog, „Über mich“ und Impressum waren im Menü verlinkt, zeigten aber eine leere Seite oder nur eine Überschrift. Ohne `title` fehlte außerdem der Seitentitel im Browser-Tab.

Änderungen:

| Datei | Änderung |
| --- | --- |
| `content/bier/_index.md` | Dummy-Seite: Lead, Hinweis „im Aufbau“, Abschnitte Ausbildung, Verkostungen, Bierstile, Verweis auf die Hopfologie |
| `content/blog/_index.md` | Dummy-Seite: Lead und Hinweis „im Aufbau“; bewusst ohne `layout = "simple"`, damit Beiträge später gelistet werden |
| `content/about/_index.md` | bestehender Satz als Lead, Hinweis „im Aufbau“, Links zu den vier Bereichen, Platzhalter für Vorstellung und Kontakt |
| `content/impressum/_index.md` | Dummy-Seite: Name, Ort und E-Mail aus der Datenschutzerklärung, übrige Abschnitte als Platzhalter, Link zur Datenschutzerklärung |
| `content/cc/gallerie/_index.md` | Dummy-Seite mit Hinweis „im Aufbau“ (nicht im Menü, war aber als leere Seite erreichbar) |

Alle fünf Seiten haben jetzt `title` im Front Matter; die Überschriften `# Bier`, `# Über mich` und `# Impressum` im Text sind dafür entfallen. Platzhaltertexte beginnen mit „Platzhalter:“ und lassen sich so per Suche finden. Geprüft wurde das erzeugte HTML (Titel, Texte, interne Links); eine Sichtprüfung im Browser steht noch aus.

Offen: Das Impressum erfüllt die Offenlegungspflicht weiterhin nicht (siehe Auffälligkeit 4).

### 1. Oktober 2026: Google Analytics und Datenschutz-Link im Cookie-Dialog

Ausgangslage: Google Analytics wurde auch nach Einwilligung nicht geladen, und der Link zur Datenschutzerklärung im Klaro-Dialog führte auf Unterseiten ins Leere (z. B. `/podcasts/datenschutz`).

Ursachen:

- In `analytics.html` standen zwei `<script>`-Tags innerhalb eines äußeren `<script type="text/plain">`. HTML erlaubt keine verschachtelten Script-Tags: Der äußere Block endete am ersten `</script>`, der Konfigurationsblock lief ohne Einwilligung, und ein überzähliges `</script>` blieb im `<head>`.
- Das Attribut `data-klaro-service` kennt Klaro nicht; `klaro.js` sucht Elemente über `data-name`. Der Block wäre also auch ohne Verschachtelung nie aktiviert worden.
- `privacyPolicyUrl: 'datenschutz'` war relativ zur aktuellen Seite.

Änderungen:

| Datei | Änderung |
| --- | --- |
| `layouts/partials/analytics.html` | zwei getrennte Tags mit `type="text/plain"`, `data-type="application/javascript"` und `data-name="google-analytics"`; das externe Skript mit `data-src` statt `src` |
| `static/klaro/config.js` | `privacyPolicyUrl: '/datenschutz/'` |

Sichtbare Folge: Nach Einwilligung startet das Tracking jetzt tatsächlich; ohne Einwilligung läuft kein Analytics-Code mehr. Geprüft wurden das erzeugte HTML und die Attribut-Auswertung in `klaro.js`; ein Test im Browser (Einwilligung geben, Netzwerk-Tab auf `gtag/js` prüfen) steht noch aus.

## Auffälligkeiten

### Funktional

1. *Behoben am 1. Oktober 2026:* Google Analytics wurde nie geladen (siehe Änderungsprotokoll).
2. *Behoben am 1. Oktober 2026:* Der Link zur Datenschutzerklärung im Klaro-Dialog war relativ (siehe Änderungsprotokoll).
3. *Behoben am 28. Dezember 2026:* Hugo-Version und Theme passten nicht zusammen; mit Hugo 0.173.1 brach der Build ab. Behoben durch das Update auf Blowfish v3.15.0 (siehe Änderungsprotokoll).

### Inhaltlich

4. **Impressum ist unvollständig.** Die Seite ist im Footer verlinkt, enthält aber nur Name, Ort und E-Mail-Adresse aus der Datenschutzerklärung; Offenlegung, Haftung und Urheberrecht sind Platzhalter. Für eine öffentlich erreichbare österreichische Website besteht eine Offenlegungspflicht (§ 25 MedienG, ggf. § 5 ECG).
5. **Menüpunkte ohne echten Inhalt.** Blog, Bier und "Über mich" sind im Hauptmenü verlinkt, zeigen aber nur Dummy-Seiten mit dem Hinweis „im Aufbau“.
6. **Uneinheitliche Benennung.** Menüeintrag "Coder", Seitentitel "Coding", Pfad `/coder/`. Der Ordner `gallerie` weicht von der deutschen Schreibweise "Galerie" ab und landet so in der URL.
7. *Behoben am 28. Dezember 2026:* Front Matter uneinheitlich. Zwei Seiten (`cc`, `datenschutz`) haben keinen `title` und schreiben `Layout` groß, die übrigen haben `title` und `layout`. Hugo behandelt beides gleich, aber ohne `title` fehlt der Seitentitel im Browser-Tab und in Suchergebnissen.

### Aufräumen

8. **`.DS_Store` und `.hugo_build.lock` sind eingecheckt.** Sechs `.DS_Store`-Dateien und die Lock-Datei gehören in die `.gitignore` und aus dem Index entfernt.
9. **Veraltete Build-Ausgabe.** `public/` enthält noch `coding/` und `fotografie/` aus der Struktur vor dem Umbau. Das Verzeichnis ist ignoriert; wer es direkt hochlädt, veröffentlicht die alten Seiten mit. `hugo --cleanDestinationDir` räumt auf.
10. **Bilder der Coding-Seite sind überdimensioniert.** Die PNGs sind 1.400 bis 1.920 px breit und werden mit 128 bis 160 px angezeigt. Da sie in `static/` liegen, verkleinert Hugo sie nicht.
11. **Leere Dateien.** `config/_default/module.toml` und `.vscode/settings.json` haben keinen wirksamen Inhalt.
