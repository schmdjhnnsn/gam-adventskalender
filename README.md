# Adventskalender (Vanilla HTML/CSS/JS)

24 Türchen, die sich ab dem jeweiligen Dezembertag öffnen lassen. Reines HTML/CSS/JS – kein Build, kein Framework, kein Backend. Die Türchen-Inhalte liegen direkt im Code.

## Dateien

- `index.html` – Grundgerüst (lädt `style.css` + `app.js`)
- `index2.html` – Single-File-Variante: komplettes CSS und JS inline in einer Datei (z. B. fürs direkte Einbetten per iframe; Live: `/index2.html`). **Nur hier gepatcht (nicht in den Quelldateien):** alle Footer-Links unsichtbar (Textfarbe = Hintergrund) und alle Links in den Türchen öffnen per `window.open(…, '_blank', 'noopener')` im Standard-Browser (wichtig im SharePoint-Iframe). Achtung: wird `index2.html` neu aus `index.html`/`style.css`/`app.js` generiert, müssen diese beiden Patches erneut eingespielt werden.
- `index4.html` – Single-File-Variante, die die Türchen **live aus einer externen CSV-Quelle** lädt (Spreadsheet; ID/URL in `CONFIG.SHEET_ID`/`SHEET_CSV_URL` hinterlegt, Abruf als CSV). Fallback bei Fehler: `TUERCHEN`-Block + Hinweis. Quell-URL muss öffentlich lesbar freigegeben sein. **Mit Passwort-Gate** (`GATE_PASSWORD` im Inline-JS, z. B. `GAM`): Vollbild-Abfrage vor dem Rendern. Achtung: clientseitig = nur Abdeckung, das Passwort steht im Quelltext; echter Schutz braucht serverseitiges Auth. (Live: `/index4.html`)
- `style.css` – Gestaltung (Farben zentral in `:root`: `--bg` #1D0B40, `--base` #5920C0, `--accent` #FF3300, `--text` #FFFFFF, `--gold` #FFD700)
- `app.js` – Logik **und** Inhalte

## Inhalte pflegen: TUERCHEN-Block in `app.js`

Direkt unter `CONFIG` steht der gut kommentierte Block `const TUERCHEN = [ … ]` — dort werden alle 24 Türchen hinterlegt (anstelle einer externen CSV-/Spreadsheet-Quelle). Pro Türchen ein Objekt:

| Feld | Bedeutung |
|---|---|
| `tag` | Nummer 1–24; Türchen `tag` ist ab dem `tag`. Dezember offen |
| `spruch` | Spruch des Tages (HTML erlaubt: `<br>`, `<b>`, `<i>`, `<a href="…">`) |
| `ueberschrift` | Überschrift im geöffneten Türchen (HTML erlaubt) |
| `text` | Fließtext (HTML erlaubt, z. B. `<br>` für Zeilenumbruch) |
| `bild` | Bild-URL (nur http/https) oder `''` für kein Bild |
| `linkText` | Link-Beschriftung oder `''` |
| `linkUrl` | Link-Ziel (nur http/https) oder `''` |

Sicherheitshinweis: In `spruch`/`ueberschrift`/`text` wird HTML gerendert, aber über eine Tag-Whitelist gefiltert — `<script>`, Event-Handler und Nicht-http(s)-Links werden entfernt.

Änderung im Block → committen → mergen; GitHub Pages baut `main` automatisch neu. Danach `index2.html` neu generieren lassen (sagen Bescheid).

## Verhalten

- Das Datum wird im Browser in der Zeitzone `Europe/Berlin` ermittelt (konfigurierbar in `CONFIG.TIMEZONE`). Vor dem 1.12. sind alle Türchen verschlossen, am 1.12. öffnet Türchen 1, …, ab dem 24.12. sind alle 24 offen.
- Verschlossene Türchen zeigen beim Klick einen Hinweis, wann sie sich öffnen.
- Geöffnete Türchen merkt sich die Seite pro Gerät im Browser (localStorage, Schlüssel `adventskalender-geoeffnet-<Jahr>`). Rücksetzen über den Footer-Link „Geöffnete Türchen zurücksetzen“ oder DevTools → Application → Local Storage. Die Datumssperre bleibt davon unberührt.
- Türchen-Anordnung über `SHUFFLE_DOORS` (feste Jahreszahl als Seed).

## Testen: Sperre per URL-Parameter deaktivieren

Standardmäßig ist die Datumssperre aktiv. Per Klick auf den Footer-Link **°°°** (aria-label „Zeitsperre testweise ausschalten“) werden alle 24 Türchen sofort entsperrt — direkt in der Seite, ohne URL-Änderung und ohne Neuladen. Alternativ funktioniert weiterhin der URL-Parameter `?sperre=aus`, z. B. `https://<user>.github.io/<repo>/?sperre=aus`. Ohne Parameter (oder mit `?sperre=an`) bleibt die Sperre datumsbasiert. Im Testmodus zeigt die Statuszeile einen entsprechenden Hinweis.

Die Footer-Links tragen als Beschriftung die Symbole `***` (Zurücksetzen) und `°°°` (Zeitsperre umschalten), mit Klartext-`aria-label` für Screenreader. In `index2.html` sind sie zusätzlich farblich unsichtbar (Textfarbe = Hintergrund), aber klickbar und per Tastatur fokussierbar.

## Hinweise

- Das Datum wird clientseitig gelesen und kann theoretisch vom Besucher manipuliert werden. Für ein privates Spaßprojekt unproblematisch; eine harte Sperre bräuchte ein Backend.
- Es werden keine Cookies gesetzt und kein Tracking eingesetzt.
- Barrierefreiheit: Türchen sind echte `<button>`-Elemente (Tastatur bedienbar), mit `aria-disabled`/`aria-label`, sichtbarem Fokus und `prefers-reduced-motion`-Support.
