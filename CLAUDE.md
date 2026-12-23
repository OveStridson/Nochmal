# Nochmal? – Projektregeln

Persönliche Web-App: Lieferdienst-Bestellungen nach der Lieferung bewerten (🟢 wieder / 🟡 okay / 🔴 nie wieder), durchsuchen und mit einer zweiten Person per Datei teilen. Hauptgerät: iPhone, abends auf dem Sofa. Zweitgerät: PC.

Live: https://ovestridson.github.io/Nochmal/

## Harte Regeln
- **Eine Datei:** alles in `index.html` (HTML, CSS, JS). Kein Build, kein npm, kein Framework, keine Bibliothek, kein CDN.
- **Zero-API-Key, kein Server, kein Tracking.** Muss als statische Seite auf GitHub Pages und per `python3 -m http.server` laufen.
- **Keine externen Fonts.** Schrift: System-Stack (`ui-rounded`, `system-ui` …).
- **Keine Marken:** keine Lieferando-Logos, kein Lieferando-Orange, keine echten Logos. Icons sind eigene SVGs.
- **UI-Texte auf Deutsch.**
- Nutzertext immer mit `esc()` in `innerHTML` einsetzen.

## Speicher
- **Nur lokal im Browser** – Sinn der Regel: kein Online-Speicher/Cloud-Dienst, der Geld kostet. Lokale Browser-Speicher (localStorage, IndexedDB) sind erlaubt.
- Präfix **`nochmal`** überall (Domain wird mit GameRegal geteilt!).
- `localStorage`: Keys `nochmal_v1` (Einträge ohne Fotos), `nochmal_user`, `nochmal_anim`, `nochmal_accent`, `nochmal_inbox` (`{ from, ids, at }` – „Neu von …“ nach einem Import mit fremdem Autor; weg nach „Gesehen“ oder 7 Tagen, gelöschte/fehlende IDs werden ignoriert), `nochmal_alias` (`{ alterName: neuerName }` – Umbenennungen aus dem Import), `nochmal_evenings` (Gast-Abende: `[{ id, restaurant, cuisine, dishes: [string], createdAt }]`, max. 200).
- **Ausnahme Gast-Modus:** dort wird einzig `nochmal_gastname` gelesen/geschrieben (Name vorausfüllen) – sonst nichts, auch keine IndexedDB. `GUEST` wird ganz oben erkannt, bevor irgendein anderer Key gelesen wird. Lesen/Schreiben immer über `store.get/set` (try/catch).
- `IndexedDB` „nochmal“, Store `photos`: Fotos, Schlüssel = Eintrags-id. Beim Start komplett in die Map `photos` geladen (`loadPhotos`), Zugriff über `photoOf(e)`, Schreiben über `setPhoto/setPhotos`.

## Datenmodell
Ein Eintrag = eine Bewertung:
`{ id, restaurant, cuisine, dish, price|null, verdict:'good'|'ok'|'bad', note, author, by?, guest?, eveningId?, createdAt, updatedAt, deleted, demo? }`
- `author` = wessen Urteil es ist. `by` = wer den Eintrag angelegt hat, nur gesetzt, wenn das jemand anderes war („im Namen von“, Editor-Feld „Bewertet von“).
- `guest` = Name des Gasts, `eveningId` = Abend, über den die Bewertung kam (nur bei Gast-Bewertungen; `author` = Gastname, `by` = Host). Bleiben bei Export/Import erhalten; alte Einträge ohne diese Felder funktionieren unverändert.
- `photo` steht **nur in Exportdateien** (JPEG-Data-URL). Auf dem Gerät liegt es in der IndexedDB (siehe Speicher). `shrinkPhoto()` rechnet auf max. 1200 px / ca. 250 KB herunter. Beim Löschen eines Eintrags wird sein Foto entfernt.
- Küchen (`CUISINES`): Pizza, Pasta, Burger, Döner, Schnitzel & Deutsch, Griechisch, Orientalisch, Hähnchen, Asiatisch, Sushi, Indisch, Mexikanisch, Bowl & Salat, Frühstück, Süßes, Sonstiges – jede mit eigenem SVG-Icon + Poke-Animation. Nur Essen, kein Non-Food.
- `id` über `uuid()` (hat Fallback, weil `crypto.randomUUID` über http fehlt).
- Jede Änderung setzt `updatedAt` neu.
- **Nie hart löschen**, sondern `deleted:true` (Lösch-Markierung, sonst holt der Import den Eintrag zurück). Ausnahme: Demo-Daten.
- Restaurants und Gerichte werden abgeleitet, nicht gespeichert: gruppiert über `norm()` (klein, ohne Akzente, ß→ss).
- Gericht-Status: letzte Bewertung je Autor; sind die Urteile uneins → `mixed` („Geschmackssache“).
- Bearbeiten/Löschen nur für eigene Einträge: `canEdit(e)` = `author === user || by === user`.
- `demo:true`: wird nie exportiert, geteilt oder importiert; „Demo-Daten entfernen“ löscht nur diese.

## Teilen & Import
- Format (`.txt`): lesbare Kopfzeilen, dann `\n---\n`, dann JSON `{ app:'nochmal', v:2, from, exportedAt, entries }` (v2: Fotos werden mitgeschickt).
- Senden über `navigator.share({files})`, sonst Download. Gedacht für Telegram.
- Import = Zusammenführen über `id`: neu → hinzufügen, bekannt → neueres `updatedAt` gewinnt. Nichts doppelt.
- Stehen fremde Namen in der Datei, fragt erst ein Sheet, wie sie heißen sollen (vorausgefüllt aus `nochmal_alias`). Die Umbenennung gilt auch für vorhandene Einträge (ohne `updatedAt` zu ändern). Beim Export werden die Namen über `nochmal_alias` zurückübersetzt, damit die andere Person ihre Einträge unter ihrem eigenen Namen bekommt.
- Formatänderungen nur abwärtskompatibel (`v` hochzählen, alte Dateien weiter lesbar).
## Gast-Bewertungen per Link
- **Host:** „Gäste bewerten lassen“ (Tab „Gäste“) → Auswahlmenü „Bekanntes Restaurant“ (`knownRestaurants()`: aus Bewertungen **und** früheren Abenden, füllt Name, Küche und Gericht-Vorschläge, „+ Alle“) oder neues Restaurant → Küche, Gerichte (max. 12) → Abend in `nochmal_evenings` → Link + „Teilen“/„Kopieren“. Text: „{Küchen-Emoji} Wie war's bei {Restaurant}? Bewerte in 10 Sekunden: <Link>“.
- **Link:** `LIVE_URL#gast=<base64url(JSON)>`, JSON `{ v:1, e:abendId, r:restaurant, c:cuisine, d:[gerichte], h:hostname, a:akzentfarbe }`. UTF-8 über `b64enc/b64dec` (TextEncoder/TextDecoder).
- **Gast-Modus** (gleiche `index.html`, `startGuest()`): nur die Gast-Ansicht, kein Dashboard, keine Tab-Leiste, keine Demo. Name (max. 30) + pro Gericht drei Ampel-Knöpfe (≥ 48px, nochmal tippen = abwählen), Schnell-Chips `NOTE_CHIPS` + Freitext. Reaktionen: 🟢 Herzen/Konfetti, 🟡 Achselzucken, 🔴 Stempel. Senden gesperrt mit lockerem Hinweis, bis Name + 1 Bewertung da sind. „Teilen“ nur mit `navigator.share`, sonst „Kopieren“ volle Breite (Fallback `execCommand`, zuletzt Text zum Selbst-Markieren).
- **Teilen** (`shareText`) liefert `ok` / `abort` / `fail`. `fail` = Teilen geht hier nicht (sofortiger Fehler, oder unter Android nach 1,5 s kein Teilen-Fenster – z. B. Telegram-Browser) → es wird automatisch kopiert und der Teilen-Knopf verschwindet (`shareBroken`). Nur ein echtes Abbrechen durch den Nutzer kopiert nichts.
- **Antwort-Nachricht:** lesbare Zeilen („Nochmal? – Bewertung von {Name} für {Restaurant}“, „🟢 Gericht – Notiz“), am Ende eigene Zeile `NM1:<base64url(JSON)>`, JSON `{ v:1, e:abendId, g:gastname, x:[{ d:gericht, v:verdict, n:notiz }] }`.
- **Import** („Gäste-Antworten einfügen“, `importGuestText`): erst `clipboard.readText()`, sonst Textfeld. Findet alle `NM1:`-Codes per Regex. Restaurant/Küche kommen aus dem **lokalen** Abend (unbekannter Abend → „Abend nicht gefunden“), nur Gerichte des Abends. ID deterministisch `<abendId>-<slug(gast)>-<slug(gericht)>` (`idPart`, Emoji-only → Hash) → erneute Bewertung überschreibt, gleiche Nachricht doppelt = nichts Neues. Alles läuft durch `clean()`.
- Link- und Code-Daten sind nicht vertrauenswürdig: validieren (`parseGuestLink`, `isId`), mit `cap()` nach Zeichen kappen, nur über `esc()` anzeigen. Kaputter Link → freundliche Fehlermeldung.
- **Anzeige:** „Gast: {Name}“ an Stimmen und im Verlauf; gesammelt im Tab „Gäste“. Gäste zählen nicht als Person für „Eure Lieblinge“, „Bewertet von“ und das Umbenennen-Sheet.
- Bekannte iOS-Grenze: Homescreen-Web-Apps haben eigenen Speicher, Links aus Telegram öffnen nicht dorthin. Darum Datei statt Link.

## Design
- **Nur Abendmodus (dunkel).** Farben ausschließlich über CSS-Variablen.
- Akzentfarbe ist wählbar: `applyTheme()` leitet `--accent`, `--accent-rgb`, `--accent-ink`, `--bg`, `--surface*`, `--line` daraus ab. **Nie eine Akzentfarbe hart codieren**, sondern `var(--accent)` bzw. `rgba(var(--accent-rgb), x)`.
- Ampel `--good/--ok/--bad` ist fix und reserviert. Immer Farbe **plus** Symbol (✓ ~ ✕).
- Flächen über Helligkeit trennen (`--surface`, `--surface2`), nicht über Rahmen; Listen mit Haarlinien. Überschriften groß und fett (`.shelf`), keine Großbuchstaben-Labels, keine Leuchteffekte.
- Mobile first: Eingabefelder mindestens **16px** (sonst zoomt iOS), `touch-action: manipulation`, Tippflächen ≥ 44px, `env(safe-area-inset-*)`, keine horizontale Scrollleiste, max. Breite 680px.
- Niemals `user-scalable=no` / `maximum-scale`.

## Animationen
- Nur CSS-Keyframes, Neustart über `restart(el, cls)`.
- UI-Feedback kurz (150–300 ms), darf nie das Tippen blockieren. Charakter-Animationen (Icon-„Poke“, Stempel, Lieferroller) dürfen länger.
- Alles respektiert den Schalter (`animOn()`, Klasse `.no-anim`) und `prefers-reduced-motion`.
- View Transitions nur über `go()`, mit Fallback ohne Animation.

## Code-Aufbau
- Abschnitte im Script sind mit `/* ===== Name ===== */` markiert. Erst den passenden Abschnitt lesen, nicht die ganze Datei.
- Klicks laufen über Event-Delegation mit `data-act="…"` (ein `switch`). Neue Aktionen dort ergänzen.
- Ansichten: `renderHome` / `renderList` / `renderDetail`; Sheets: `openSheet` / `closeSheet`.

## Aufbau der App (Tabs)
Look wie eine native Liefer-App, aber mit eigener Farbe und eigenen Icons. Untere Tab-Leiste `#tabbar` (`TABS`, `syncTabs()`, `setTab()`), aktiver Tab in `ui.tab`; `renderHome()` rendert den aktiven Tab. In der Restaurant-Ansicht (`ui.view === 'detail'`) ist die Leiste ausgeblendet, dafür unten „Gericht bewerten“.
- **Start** (`renderStart`): Begrüßung (`greeting()`), Suche (klebt oben), runde Küchen-Icons `#cats`, dann `#dash` (`dashHTML()`), Demo-Hinweis, Restaurantkarten mit Titelbild.
  - `#dash`: Banner „Was gibt’s heute?“ (`roll()`: Slot-Machine ~1,2 s, Ergebnis in `ui.pick`, ohne Animation sofort, ohne ✓-Gerichte ein Hinweis) · „Neu von {from}“ aus `nochmal_inbox` · „Eure/Deine Lieblinge“ (bei mehreren Autoren nur, was alle mit ✓ bewertet haben; max. 10). Demo-Daten zählen mit.
  - Nur ohne Suchtext und Küchen-Filter sichtbar (`dashOn()`). `renderList` schaltet nur `#dash.hidden` um, beim Tippen nie neu rendern.
  - Leerer Zustand (`emptyHTML()`): Roller + Tüte, „So geht’s“, Erster Eintrag / Demo / Import.
- **Lieblinge** (`renderFavsTab`, `renderPersonList`): ✓-Gerichte je Person (`ui.person`) oder „Gemeinsam“ (`TOGETHER`), mit Suche und Küchen-Filter.
- **+**: neue Bewertung (Editor-Sheet).
- **Gäste** (`renderGuestsTab`, `renderGuestList`): Link erstellen, Antworten einfügen, letzte 10 Abende (antippen = Link nochmal teilen), alle Gast-Bewertungen mit Suche.
- **Profil** (`renderProfile`): Name (speichert sofort), Statistik (`countUp()`), Farbe, Export/Import, Animationen, Daten löschen.
- Titelbild `coverHTML()`: neuestes Foto des Restaurants, sonst Farbfläche mit Küchen-Icon.
- App-Icon: kleines PNG als Data-URI im `<head>` (`apple-touch-icon`).

## Arbeitsweise
- Kleine, gezielte Änderungen statt Datei neu schreiben.
- Nach Änderungen kurz in 390px Breite prüfen (Handy).
- Commit-Nachrichten kurz, auf Deutsch.

## Ideen (noch nicht gebaut)
- Hash-Link als Abkürzung fürs Teilen einzelner Einträge (Gast-Links nutzen schon `#gast=` + `b64enc`).
