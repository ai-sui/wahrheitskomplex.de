# Änderungsprotokoll wahrheitskomplex.de

Dieses Protokoll führt die inhaltlich relevanten Änderungs-Runden, damit
Norbert und Ralph nachvollziehen können, was wann auf Anregung welcher
E-Mail in die Site eingeflossen ist. Technische Detail-Commits stehen im
Git-Log.

## Rollback

Vor jeder Aufräum-Runde wird ein Git-Tag der Form
`backup-pre-cleanup-YYYYMMDD-HHMMSS` gesetzt und auf das Remote
gepusht. Der Stand vor einer Runde lässt sich jederzeit zurückspielen:

```sh
# Alle Backup-Tags anzeigen
git tag -l 'backup-pre-cleanup-*'

# Stand eines bestimmten Tags ansehen (read-only)
git checkout backup-pre-cleanup-20260524-222335

# Vollständiger Hard-Rollback auf den Tag (überschreibt main!)
git switch main
git reset --hard backup-pre-cleanup-20260524-222335
git push --force-with-lease origin main
```

`--force-with-lease` schützt vor dem versehentlichen Überschreiben von
zwischenzeitlich gepushten Commits anderer.

## Runden

### 04.12.2026 – Norbert-Runde 23 (Bebilderung der Featured-Chronik)

Backup-Tag: `backup-pre-haering-20261204-075609`

Eingeflossene Mail (3.12., 15:04): Norbert bestätigt den neuen
VRM-Titel (ist seit 3.12. drin) und schickt vier Screenshots als
Bildvorschläge für die vier featured Chronik-Einträge aus Runde 22.
Für Auenwald liegen zwei Varianten bei (Deutschland-Karte mit Punkt,
Gemeindewappen mit Wildschwein). Zusätzlich im Anhang: ein neues
Farb-Portrait von Lg Nguyen, das er für sein eigenes Bild auf der
Site anbietet.

Umgesetzt:

- **Drei Chronik-Thumbs** nach [`public/chronik-thumbs/`](public/chronik-thumbs/):
  - `auenwald-wappen.png` (Gemeindewappen, 76 KB) für den
    Auenwald-Eintrag am 05.11. Die Deutschland-Karte wurde nicht
    genommen, weil sie zu generisch ist und keinen Lokalbezug trägt.
  - `nius-wir-drucken-weiter.jpg` (Nius-Titelseite mit Stempel,
    145 KB, aus 491 KB PNG komprimiert) für den VRM-Eintrag am 26.11.
  - `us-botschaft-dmstv2.png` (Header der US-Botschaft-Stellungnahme,
    96 KB) für den DMStV-Protest am 17.11.
- **Drei Chronik-Einträge** in [`src/data/chronik.ts`](src/data/chronik.ts)
  um `thumb` und `imageCredit` erweitert. Der vierte featured-Eintrag
  (Rundfunkkommission am 17.11.) bleibt ohne Bild, weil Norbert keinen
  Screenshot mitgeschickt hat.
- **Portrait-Austausch zurückgestellt**: Das aktuelle
  [`public/haering-portrait.jpg`](public/haering-portrait.jpg) (s/w,
  800×1169, Mai 2026) wird in [`src/components/BookSection.astro`](src/components/BookSection.astro)
  verwendet. Ein Tausch gegen das Farb-Portrait von Lg Nguyen
  (3744×5472) wäre naheliegend, wurde aber von Norbert nicht explizit
  gewünscht; ich frage per Mail nach, bevor ich tausche.

**Nachtrag 04.12., 09:30**: Nach Rückmeldung von Sui, dass die
Buch-Seite den offiziellen Verlags-Klappentext mit Cover trägt und
das Avatar daneben Teil derselben Einheit ist, bleibt der aktuelle
s/w-Avatar unverändert. Für das Lg-Nguyen-Portrait gibt es auf der
Site keinen sinnvollen alternativen Platz; die Portrait-Frage ist
damit erledigt.

**Nachtrag 04.12., 09:35 — Bild Rundfunkkommission**: Norbert hat
den fehlenden Screenshot zur Rundfunkkommission nachgeschickt (Kopf
der Seite der Landesregierung Rheinland-Pfalz: Wappen, Schriftzug
„Rundfunkkommission der Länder", Konferenzraum). Als
`rundfunkkommission.jpg` (141 KB, aus 510 KB PNG konvertiert) in
[`public/chronik-thumbs/`](public/chronik-thumbs/) abgelegt und am
Rundfunkkommissions-Eintrag (17.11.) als `thumb` plus `imageCredit`
eingehängt. Damit haben jetzt alle vier featured Einträge aus Runde
22 eine Bebilderung.

### 03.12.2026 – VRM-Titel nachgezogen

Backup-Tag: `backup-pre-haering-20261203-160001`

Norbert hat den Titel zum VRM-Druckhaus-Eintrag (26.11.) präziser
gewünscht. Alt: „Druckhaus VRM kündigt unter SPD- und Gewerkschafts-
druck Druckvertrag für „Nius"". Neu: „Druckhaus VRM kündigt nach
Kampagne von SPD und Gewerkschaften Vertrag mit „Nius" (zu viel
Druck)". Nur das title-Feld in [`src/data/chronik.ts`](src/data/chronik.ts)
geändert, Description und Link unberührt. Bebilderung der Einträge
VRM und Auenwald steht aus, weil die Screenshot-Anhänge noch nicht
vorliegen.

### 02.12.2026 – Norbert-Runde 22 (3 NGOs, 7 Chronik-Einträge, alphabetische Portrait-Sortierung)

Backup-Tag: `backup-pre-norbert-runde22-20261202-121052`

Eingeflossene Mail (2.12., 09:36): Norbert liefert nach Abgleich
mit seinem Blog eine Sammelliste des Rückstands. Drei neue NGO-
Porträts, sieben neue Chronik-Einträge, plus die Frage nach
alphabetischer Sortierung der Porträts.

Umgesetzt:

- **Drei neue Akteurs-Porträts**, alle fulltext: true:
  - [`src/content/actors/a4e.md`](src/content/actors/a4e.md) —
    Alliance4Europe (A4E), order 190, München. Themen DSA & NetzDG +
    Ukraine & NATO. Koordiniert das Counter Disinformation Network,
    verbreitet DISARM, personelle Überschneidung mit DISARM
    Foundation (Omri Preiss).
  - [`src/content/actors/cemas.md`](src/content/actors/cemas.md) —
    CeMAS, order 150, Berlin. Themen Hass und Hetze + DSA & NetzDG +
    Ukraine & NATO. Monitoring-Think-Tank, Landecker-finanziert,
    Hauptgegner AfD, Schwerpunkt Antisemitismus-Framing.
  - [`src/content/actors/ccnow.md`](src/content/actors/ccnow.md) —
    Covering Climate Now (CCNow), order 200, Washington D.C.
    Journalisten-Netzwerk mit über 500 Medienpartnern, Finanzierung
    über FCG als Durchleitungsstation.
- **Portrait-Übersicht alphabetisch sortiert** in
  [`src/pages/portraits/index.astro`](src/pages/portraits/index.astro):
  `localeCompare('de')` statt sort-by-order. Startseiten-Karussell
  bleibt bei kuratierter Reihenfolge nach order (HAUPTKARTEN=8).
  Hybrid-Lösung auf Ralphs Entscheidung, Norberts Nachfrage.
- **Sieben neue Chronik-Einträge** in
  [`src/data/chronik.ts`](src/data/chronik.ts), chronologisch
  einsortiert:
  - 24.02.2026 Siegburger Konsens (Rückdatierung, kein featured)
  - 05.11.2026 Auenwald / Wahlausschluss per VS-Dossier → featured
  - 09.11.2026 war bereits als Thüringen-Stellungnahme drin (Runde 21)
  - 17.11.2026 Rundfunkkommission hebelt Einstimmigkeit beim 9. MStV
    aus → featured
  - 17.11.2026 US-Außenministerium protestiert gegen DMStV-2 →
    featured
  - 17.11.2026 EU-Rat sanktioniert Chay Bowes (Chronik only, reiht
    sich in Dogru/Baud ein)
  - 19.11.2026 Europäischer Statistikwettbewerb mit NATO-
    „Nachrichtenkompetenz" (Chronik only, Nische)
  - 26.11.2026 VRM-Druckhaus kündigt Vertrag für Nius → featured

Vier featured, drei nur Chronik. Ralph-Entscheidung auf Vorschlag:
featured sind Einträge mit strukturellem Gewicht (Rundfunk­kommission,
US-Protest) oder klarem Skandalwert (Auenwald, Nius). Nicht featured
die Nischenbeiträge (Statistikwettbewerb) oder in bestehende Reihen
eingebettete Einzelfälle (Chay Bowes) sowie die Rückdatierung
(Siegburger Konsens).

### 15.11.2026 – Norbert-Runde 21 (CIR, EU DisinfoLab, Thüringen-Stellungnahme)

Backup-Tag: `backup-pre-norbert-runde21-20261115-203201`

Eingeflossene Mail (15.11., 15:43): Norbert liefert zwei neue
Porträts und eine optionale Stellungnahme vor dem Landtag Thüringen.
Ralph-Entscheidung: alle drei aufnehmen, Stellungnahme als featured
Chronik-Eintrag.

Umgesetzt:

- **Neues Akteurs-Porträt CIR** [`src/content/actors/cir.md`](src/content/actors/cir.md),
  `order: 170`, fulltext: true, Themen Ukraine & NATO + DSA & NetzDG.
  Centre for Information Resilience, London, gegr. Juni 2020, Budget
  6 Mio. Pfund (2023), staatlich finanziert von GB, USA, Kanada, D,
  NL, AUS. Gegründet von zwei Ex-Beamten des Foreign Office. Beirat
  mit Ex-CIA, Toomas Ilves, Ex-Downing-Street-Sprecher, AEI, NATO und
  MI. Liefert OSINT-Recherchen an AP, BBC, CNN, Guardian, FT,
  Washington Post.
- **Neues Akteurs-Porträt EU DisinfoLab** [`src/content/actors/eu-disinfolab.md`](src/content/actors/eu-disinfolab.md),
  `order: 180`, fulltext: true, Themen DSA & NetzDG + Ukraine & NATO.
  Brüssel, gegr. Dezember 2017, Budget 960.000 Euro (2024). Maßgeblich
  EU-finanziert, als Zivilgesellschaft behandelt. Projekte vera.ai,
  EDMO-Belux; Klimadesinformations-Bericht 2025; Jahreskonferenz
  #Disinfo (2026 in Vilnius). Aufsichtsrat Andy Pryce (CEPA) und
  Emma Winberg (Weißhelme-Umfeld).
- **Chronik-Eintrag 9.11.2026** zur Thüringen-Stellungnahme in
  [`src/data/chronik.ts`](src/data/chronik.ts) mit `featured: true` →
  erscheint auf der Startseite im „Neues"-Karussell. Zusammenfassung:
  Anhörung des Medienausschusses, Härings Langfassung zu § 109a MStV
  (KIVI-Legalisierung, Beispielfälle Multipolar, Berndt, Wallasch,
  800 Euro Prüfkosten bei Apolut, dreimonatige Speicherung in Hessen).
  Forderungen: sofortige Löschung ohne Verstoß, keine Meldungen an
  Verfassungsschutz, Ermächtigung auf nicht-jugendfreie Inhalte
  begrenzen.

### 08.11.2026 – Chronik-Nachschlag Oktober plus Neues-Karte #Disinfo2026

Backup-Tag: `backup-pre-wahrheit-20261108-161623`

Eingeflossene Mail:

- **Wahrheit** (08.11., 16:10) – Norberts gesammelte Oktober-Ergänzungen:
  fünf Chronik-Einträge und eine neue „Neues"-Karte zum
  EU-DisinfoLab-Konferenz-Konflikt. Drei PNG-Anhänge als Illustration.

Umgesetzt:

- **Neues-Karte** (`src/content/faktenchecks/disinfo2026-konflikt.md`):
  Konferenz #Disinfo2026 des EU DisinfoLab in Vilnius (7./8.10.), Session
  „USA as a FIMI threat" und die Druckwelle der Trump-Regierung auf die
  Sponsoren. Themen „DSA & NetzDG" und „Ukraine & NATO", Thumb aus
  Norberts Konferenz-Keyvisual (1280×720 mit grünem Padding).
- **Chronik, fünf Einträge nachgetragen** (`src/data/chronik.ts`):
  - 16.09.2026 – Rundfunkkommission beschließt Entwurf zur
    Plattform-Privilegierung (10. Medienänderungsstaatsvertrag). Separat
    vom bereits eingetragenen 9. MStV (KI-Durchforstung, 28.09.).
  - 15.10.2026 – EU-Rat lehnt Hüseyin Dogrus Antrag auf Aufhebung der
    Sanktionen ab, Meinungsfreiheit gilt nur „im guten Glauben".
  - 26.10.2026 – Amtsgericht Berlin verurteilt C. J. Hopkins zu
    4800 Euro nach Aufhebung des Freispruchs.
  - 28.10.2026 – Paul Brandenburg in Untersuchungshaft am Berliner
    Flughafen, mit Thumb (Screenshot X-Profil, Attribution).
  - 28.10.2026 – Ben Berndt klagt vor dem Verwaltungsgericht Köln gegen
    die Landesmedienanstalt NRW, mit Thumb (Screenshot X-Profil).
- **Bildstrategie**: die drei kleinen PNGs (385×385, 460×465, 216×234)
  zentriert auf 1280×720 gesetzt mit Hintergrundfarbe aus dem Original
  gesampelt, ImageMagick mit Lanczos-Filter.

Suchindex trifft „Brandenburg", „Berndt", „Hopkins", „Dogru",
„DisinfoLab", „Disinfo2026", „Vilnius" und „Kai Wegner" (Build-Output
verifiziert).

### 20.10.2026 – Neues-Karte BBC / Regierungsautoren

Backup-Tag: `backup-pre-wahrheit-20261020-212831`

Eingeflossene Mail:

- **Wahrheit** (20.10., 19:50) – Norbert schickt einen „Neues"-
  Beitrag zum Telegraph-Bericht über die BBC. Volltext (HTML)
  dabei plus ein Screenshot als Illustrationsvorschlag.

Umgesetzt:

- **Neues-Karte** (`src/content/faktenchecks/bbc-regierungsautoren.md`):
  Titel „BBC lässt Regierungsmitarbeiter zu sensiblen Themen Texte
  schreiben und Fakten checken". Datum 20.10.2026,
  faktenchecker-Feld „BBC Verify" (die kritisierte Instanz),
  Thema „DSA & NetzDG", Häring-Link, Quellen zusätzlich zu
  norberthaering.de auch Telegraph und Reclaim the Net.
- **Vorspann** aus Norberts erstem Absatz destilliert, inklusive
  der Aussetzung des Programms am 18.10.
- **Aufmacherbild**: Norberts PNG-Screenshot auf 1280×720 im
  16:9-Center-Crop gebracht, mit sips auf JPG-Qualität 60 reduziert
  (ca. 187 KB).
- Blog-URL mit Tippfehler im Slug („giovernment" statt „government")
  1:1 übernommen, weil nur die funktioniert.

Suchindex trifft „BBC", „Telegraph", „Regierungsmitarbeiter" und
„BBC Verify" (Build-Output verifiziert).

### 10.10.2026 – Norbert-Runde 20 (GDI: CAF Canada ist nicht die kanadische Armee)

Backup-Tag: `backup-pre-norbert-runde20-20261010-082138`

Eingeflossene Mail:

- **Fwd: Eintrag GDI Wahrheitskomplex** (10.10., 06:33) – Norbert
  leitet einen Hinweis von Leser Philipp Fess weiter: der GDI-Eintrag
  bezeichnet CAF Canada fälschlich als „kanadische Armee". Laut
  cafcanada.ca handelt es sich um den kanadischen Ableger der
  karitativen Charities Aid Foundation, nicht um das Militär.

Umgesetzt in [`src/content/actors/gdi.md`](src/content/actors/gdi.md):

- **Steckbrief**: Zeile „Staatliche Förderung: Kanadische Armee (CAF
  Canada); früher USA, GB, EU, D u.a." → „keine aktuell; früher USA,
  GB, EU, D u.a." Der Eintrag „Kanadische Armee (CAF Canada)" ist
  entfernt wie von Norbert gefordert; der nachgelagerte Hinweis auf
  die früheren Staatsgeldgeber bleibt stehen.
- **Hintergrund-Fließtext**: „... das gesamte, nur noch schmale Budget
  von der kanadischen Armee" → „... von der Organisation CAF Canada".

Keine weiteren Erwähnungen in Chronik oder anderen Porträts
betroffen (Chronik 24.1.2022 verweist korrekt auf die tatsächliche
kanadische Armee, DRI-Portrait auf die kanadische Botschaft Berlin,
nichts davon ändert sich).

### 5.10.2026 – Chronik-Descriptions wieder sichtbar

Backup-Tag: `backup-pre-chronik-descriptions-20261005-121126`

Auslöser:

- **Re: Chronik** (5.10., 11:31) – Norbert fragt zurück, wo die
  Kurzfassung der Chronik-Einträge zu sehen sei. Antwort: aktuell
  nirgends. Seit 24.5. läuft die Chronik auf `compact=true`, was
  die Description-Zeile ausblendet. Entscheidung von damals bezog
  sich auf „magere" Unterzeilen des Launch-Stands; die inzwischen
  gepflegten Kurzfassungen tragen echten Inhalt.

Umgesetzt:

- `src/pages/chronik.astro`: `compact`-Prop vom `<TimelineEvent>`
  entfernt. Alle Chronik-Einträge zeigen jetzt wieder ihre
  Description direkt unter dem Titel.
- `src/components/TimelineEvent.astro`: Kommentar an der neuen
  Rolle des `compact`-Flags justiert (bleibt für die Homepage-
  Übersicht Default, auf der Chronik-Seite ausgeschaltet).

Build-Output verifiziert: Description der neuen Gesinnungsjustiz-
Karte und älterer Einträge erscheint in `dist/chronik/index.html`.

### 5.10.2026 – Chronik-Nachschlag Gesinnungsjustiz / §130 StGB

Backup-Tag: `backup-pre-gesinnungsjustiz-20261005-095739`

Eingeflossene Mail:

- **Chronik** (5.10., 09:52) – Norbert schickt einen Chronik-
  Vorschlag zum Kabinettsbeschluss vom 30.9.: „Kabinett versteckt
  verschärfte Gesinnungsjustiz in Gesetzentwurf zum Schutz von
  Sanitätern und Feuerwehrleuten".

Umgesetzt:

- Chronik-Eintrag `2026-09-30`, Region DE, Themen „Hass und Hetze"
  und „DSA & NetzDG". Titel wortgleich zu Norberts Vorschlag.
  Kurzfassung aus dem ersten Absatz seines Tiefenartikels
  destilliert (Kern: Verschärfung des Volksverhetzungs-Paragrafen
  130 StGB versteckt im Sanitäter-Schutz-Gesetz). Häring-Link auf
  den Tiefenartikel.

Suchindex trifft „Gesinnungsjustiz", „Volksverhetzung", „Sanitäter"
und „Feuerwehrleute" (Build-Output verifiziert).

### 29.9.2026 – Neuntes MStV: Neues-Karte + Chronik-Eintrag

Backup-Tag: `backup-pre-medienstaatsvertrag-20260929-150624`

Eingeflossene Mail:

- **Wahrheitskomplex** (29.9., 14:59) – Norbert schickt zwei
  Ergänzungen zum Neunten Medienstaatsvertrag: einen entschärften
  Titel plus Vorspann für einen „Neues"-Eintrag und einen
  Chronik-Eintrag zur Entwurfs-Veröffentlichung.

Umgesetzt:

- **Neues-Karte** (`src/content/faktenchecks/medienstaatsvertrag.md`):
  Norberts entschärften Titel „Medienstaatsvertrag soll
  Medienanstalten Rechtsgrundlage für Internetdurchforstung mit KI
  geben" mit dem gelieferten Vorspann. faktenchecker-Feld auf
  „Landesmedienanstalten" gesetzt, weil das die kritisierte
  Institution ist. Thema „DSA & NetzDG", Datum 28.9.2026,
  Häring-Link zum Tiefenartikel.
- **Chronik-Eintrag** `2026-09-28`, Region DE, Thema „DSA & NetzDG":
  „Landtag Rheinland-Pfalz veröffentlicht Entwurf für Neunten
  Medienstaatsvertrag". Kurzfassung erklärt den Kern der
  Nachträglichkeit (Legalisierung der seit 2021 laufenden KI-
  Durchforstung).

Suchindex trifft „Medienstaatsvertrag", „Internetdurchforstung",
„Landesmedienanstalten" und „Rheinland-Pfalz" (Build-Output
verifiziert).

### 25.9.2026 – Chronik-Nachschlag Medienanstalt NRW / Ben Berndt

Backup-Tag: `backup-pre-berndt-20260925-192031`

Eingeflossene Mail:

- **Chronik** (25.9., 15:38) – Norbert schickt Link zum neuen
  Tiefenartikel „Medienanstalt NRW streicht im Streit mit Ben Berndt
  die Segel", ohne weiteren Text.

Umgesetzt:

- Titel, Datum und Kurzfassung direkt aus dem Blog-Artikel gezogen
  (25.9.2026). Chronik-Eintrag `2026-09-25`, Region DE, Themen
  „DSA & NetzDG" (Medienaufsicht) und „Hass und Hetze" (Anlass war
  ein Höcke-Zitat). Häring-Link auf den Tiefenartikel.

Suchindex trifft „Berndt", „Medienanstalt" und „ungeskripted"
(Build-Output verifiziert).

### 11.9.2026 – Norbert-Runde 19 (Baab-Interview „Gegen den Strom")

Backup-Tag: `backup-pre-norbert-runde19-20260911-205401`

Eingeflossene Mail:

- **Neues Video-Interview** (11.9., 20:28) – Patrik Baab hat im Rahmen
  seiner Podcast-Reihe „Gegen den Strom" ein anderthalbstündiges
  Videointerview mit Norbert Häring zum Wahrheitskomplex und der NATO
  veröffentlicht. Drei Fotos zur Auswahl.

Umgesetzt:

- **Neuer Medien-Eintrag**
  [`src/content/medien/patrik-baab-gegen-den-strom.md`](src/content/medien/patrik-baab-gegen-den-strom.md):
  Titel „Der Wahrheitskomplex: Wer im Hintergrund die Narrative
  steuert" (YouTube-Titel gekürzt), `type: video`, Host Patrik Baab,
  Outlet „Gegen den Strom", 10.9.2026, 92 Minuten, YouTube-ID
  `DIFfFFCvn1c`, Themen Ukraine & NATO + DSA & NetzDG.
- **Aufmacher-Foto**: Bild 3 aus Norberts drei Vorschlägen (das
  Show-Intro-Logo „GEGEN DEN STROM" auf Straßenszene) statt eines
  weiteren Häring-Portraits. Ralph-Entscheidung, weil das „Neues"-
  Karussell bereits mehrere Häring-Porträts zeigt und die Show-Marke
  visuell klarer heraussticht. Abgelegt als
  `public/yt-thumbs/DIFfFFCvn1c.jpg` (überschreibt das automatische
  YouTube-Thumb im Karussell).

### 27.8.2026 – Chronik-Nachschlag Campact-Werbeboykott

Backup-Tag: `backup-pre-campact-20260827-110123`

Eingeflossene Mail:

- **Wahrheitskomplex** (27.8., 08:48) – Norbert schickt einen neuen
  Chronik-Eintrag: die Kampagnenorganisation Campact hat eine
  schwarze Liste politisch missliebiger YouTube-Kanäle erstellt und
  organisiert einen Werbeboykott. Datumsvorgabe von Norbert: 24.8.

Umgesetzt:

- Chronik-Eintrag `2026-08-24`, Region DE, Themen „Hass und Hetze"
  und „DSA & NetzDG". Titel und Kurzbeschreibung wörtlich nach
  Norberts Mail. Häring-Link auf den Tiefenartikel.

Suchindex trifft „Campact", „Werbeboykott" und „YouTube"
(Build-Output verifiziert).

### 8.8.2026 – Norbert-Runde 18 (DISARM + Das NETTZ + Correctiv-Absatz)

Backup-Tag: `backup-pre-norbert-runde16-20260808-075914` (Tag-Name aus
lokaler Zählung; im CHANGELOG korrekt Runde 18, da 17 bereits vergeben).

Eingeflossene Mail:

- **Wahrheitskomplex** (7.8.) – Norbert hat zwei neue Häring-Porträts
  fertig (DISARM Foundation, Das NETTZ) und einen weiteren Absatz für
  das Correctiv-Porträt geschrieben.

Umgesetzt:

- **DISARM Foundation** als neuer Volltext-Akteur
  [`src/content/actors/disarm-foundation.md`](src/content/actors/disarm-foundation.md).
  Häring-Text 1:1 übernommen, `order: 160`, `fulltext: true`.
- **Das NETTZ** als neuer Volltext-Akteur
  [`src/content/actors/das-nettz.md`](src/content/actors/das-nettz.md).
  Häring-Text 1:1 übernommen, `order: 165`, `fulltext: true`.
- **Correctiv-Porträt**
  ([`src/content/actors/correctiv.md`](src/content/actors/correctiv.md)):
  Norberts neuer Absatz zur „Allianz für eine resiliente
  Informationsgesellschaft" am Ende des Hintergrund-Blocks eingefügt,
  mit sauberen Markdown-Links auf die Allianz-Seite und das Grundsatz-
  papier. Drei kleine Textfehler in Norberts Vorlage stillschweigend
  korrigiert (doppeltes Leerzeichen, „teilnehmenden NGOs, zur" →
  „teilnehmende NGOs zur").
- **SpinnenImNetzCard-Textzeile** um DISARM Foundation und Das NETTZ
  erweitert. Der dynamische Zähler „N weitere Porträts" springt
  automatisch nach oben, weil `allActors.length` um 2 zunimmt.

### 5.8.2026 – Wikimedia-Bilder für 6 Karten

Backup-Tag: `backup-pre-wikimedia-thumbs-20260805-202642`

Auslöser:

- Nach dem Copyright-Cleanup fehlten 9 Karten die Aufmacher. Ralph
  wollte einen Weg, der attraktiv aussieht ohne Konto oder Kosten:
  Wikimedia Commons unter freier Lizenz mit Fotograf-Attribution.

Umgesetzt:

- **6 Karten mit Wikimedia-Bildern bebildert**:
  ard-faktenfinder-merz (Steffen Prößdorf, CC BY-SA 4.0),
  pistorius-faktenfuchs (Daniel Biskup, CC BY-SA 3.0),
  ganser-guerot-krone (Dirk Wächter, CC BY-SA 4.0),
  apa-rotoren (Gunther Tschuch, CC BY-SA 4.0),
  dpa-wahl-prebunking (Daniel Schwen, CC BY-SA 4.0),
  afp-faktencheck (Impfin, CC BY-SA 3.0). Alle heruntergeladen mit
  User-Agent-Header, auf 1280×720 zugeschnitten (16:9), Center-Crop
  je nach Original-Orientierung.
- **Schema erweitert** (`src/content.config.ts`): `credit` und
  `creditUrl` als optionale Felder für Fakten­check-Frontmatter.
- **FaktencheckCard** rendert die Attribution als kleine, halb-
  transparente Textzeile unten links im Bild-Overlay. Wenn
  `creditUrl` gesetzt ist, wird das Credit als Link auf die
  Commons-Seite ausgeführt.
- **`faktenchecks.astro` und `index.astro`**: `credit` und
  `creditUrl` aus dem Frontmatter an die Karte weitergegeben.
- **Verbleibende drei ohne Bild**: pflanzensprengstoff,
  dw-ndr-rostock, siggelkow-rechtsextremismus. Auf Wikimedia gibt
  es dazu keine sinnvollen freien Alternativen. Karten laufen auf
  den typografischen Fallback.

Verifikation im Build: alle sechs Credits erscheinen im HTML.

### 5.8.2026 – Copyright-Cleanup nach dpa-Abmahnung

Backup-Tag: `backup-pre-copyright-cleanup-20260805-201454`

Auslöser:

- **Fwd: dpa Picture-Alliance GmbH gegen Sie YV2619839** (5.8.,
  13:30) – KSP-Kanzlei mahnt Norbert für ein Bild auf
  `/faktenchecks/` ab, konkret
  `transgender-gesetz-tagesschau.jpg`. Norbert zahlt und bittet, die
  Bilder von Merz und Ganser zu prüfen. Analyse zeigt: alle diese
  Bilder stammen aus derselben Auto-Fetch-Runde des enrich-Skripts
  vom 20.5., das og:images von Tagesschau (mit Agentur-Bildern) heruntergeladen hatte. Damit systemisches Risiko.

Umgesetzt (Variante C):

- **9 riskante Bilder gelöscht** aus `public/faktencheck-thumbs/`:
  ard-faktenfinder-merz, ganser-guerot-krone, pflanzensprengstoff,
  pistorius-faktenfuchs, siggelkow-rechtsextremismus, dw-ndr-rostock,
  apa-rotoren, dpa-wahl-prebunking, afp-aufmacher. Zugehörige
  `thumbOverride:`-Zeilen aus den md-Dateien entfernt.
- **enrich-Skript deaktiviert**: `scripts/enrich-faktencheck-thumbs.mjs`
  wirft jetzt beim Start eine Fehlermeldung mit Begründung. Header
  dokumentiert das Warum.
- **FaktencheckCard-Fallback aufgewertet**: statt zentriertem
  Faktenchecker-Namen jetzt eine ruhige Text-Komposition (Sektions-
  Label oben, Faktenchecker-Name groß mittig, Datum unten), sanfter
  Akzent-Verlauf oben rechts für Textur, Hover-Badge „Tiefenartikel
  ↗". Ganze Fallback-Fläche ist jetzt Link. Kein weiteres Bild.
- **Verbleibende freigegebene Bilder**: dpa-gerichtsurteil (Achgut,
  von Norbert freigegeben), spiegel-stoecker-dteam,
  tagesschau-vitamin-d, zdf-nordstream (alle drei von Norbert selbst
  geschickt), transgender-gesetz-tagesschau (bezahlt).

Verifikation im Build: Suche greift weiter (Ganser, Merz,
Pflanzensprengstoff), Manifest zeigt nur die 5 freigegebenen
Bilder, Build fehlerfrei.

### 3.8.2026 – SEO-Meta /faktenchecks dynamisch

Backup-Tag: `backup-pre-faktenchecks-meta-20260803-105850`

Auslöser:

- Ralph 3.8.: Screenshot einer Link-Vorschau zeigt widersprüchliche
  Zahlen. Titel „10 dokumentierte Fehlgriffe", Description „18 Fälle".
  Beide waren fest verdrahtet und veraltet.

Umgesetzt:

- `src/pages/faktenchecks.astro`: `title` und `description` beziehen
  die Anzahl jetzt aus `faktenchecks.length`. Beide Felder bleiben
  damit automatisch konsistent, wenn Karten dazukommen oder wegfallen.
  Nebenbei ausgemistet: „Verdict" (Anglizismus) raus, statt „Aktenlage"
  jetzt „Vorspann und Quellen" — deckt das aktuelle Karten-Layout.

Verifikation im Build: aktuelle Zahl 14 erscheint konsistent in
`<title>` und `<meta name="description">`.

### 31.7.2026 – Chronik-Nachschlag Xenia Fjodorowa

Backup-Tag: `backup-pre-xenia-fjodorowa-20260731-165951`

Eingeflossene Mail:

- **Chronik** (31.7., 15:13) – Norbert schickt einen weiteren
  Chronik-Eintrag: Frankreichs Regierung weist die russische
  Journalistin Xenia Fjodorowa wegen russlandfreundlicher
  Berichterstattung des Landes.

Umgesetzt:

- Chronik-Eintrag `2026-07-31`, Region FR, Themen „Ukraine & NATO".
  Titel und Kurzbeschreibung wörtlich nach Norberts Mail. Häring-
  Link auf den Tiefenartikel. Datum aus Norberts Blog übernommen
  (Beitrag ist vom 31.7.2026).

Suchindex trifft „Fjodorowa", „Xenia" und „Ausweisung"
(Build-Output verifiziert).

### 31.7.2026 – Leser-Korrektur (Komma ISD-Steckbrief)

Backup-Tag: `backup-pre-isd-komma-fix-20260731-093603`

Eingeflossene Mail:

- **Kleiner Fehler** (30.7., 21:09) – Norbert leitet erneut eine
  Leser-Mail von Thomas Seng weiter: im ISD-Porträt fehlt im
  Steckbrief-Absatz zu Havlicek ein Komma zwischen „NewsGuard" und
  „Global Coalition on Internet Safety".

Umgesetzt:

- `src/content/actors/institute-for-strategic-dialogue.md`: Komma
  zwischen „NewsGuard" und „Global Coalition on Internet Safety des
  World Economic Forum" ergänzt. Ansonsten unverändert.

### 29.7.2026 – Norbert-Runde 17 (REspect-Porträt, 28.7.)

Backup-Tag: `backup-pre-respect-portraet-20260729-061756`

Eingeflossene Mail:

- **Respect im netz** (28.7., 22:19) – Norbert schickt das komplette
  Volltext-Porträt für die Meldestelle „REspect! Im Netz". Auf
  wahrheitskomplex.de stand die Karte bisher als Stub mit „Profil
  folgt".

Umgesetzt:

- `src/content/actors/respect.md`
  - Name auf „REspect! Im Netz" gesetzt (Norberts Schreibweise mit
    großem „E").
  - Volltext-Body eingebaut (Norberts HTML zu Markdown konvertiert,
    Steckbrief-Liste, Melde- und Löschbitten-Statistiken, Trusted-
    Flagger-Kanal, Leitfaden-Depublizierung).
  - `fulltext: true`.
  - Kernkritik, kurzbeschreibung, finanzierung und reichweite an
    Norberts Aussagen angepasst (Task-Force, Verfassungsschutz,
    Jugendstiftung Baden-Württemberg, Bundesprogramm „Demokratie
    Leben!" plus Bayerische Staatsregierung).
  - haeringLink auf
    `https://norberthaering.de/spinnen-im-netz/respect/`.
- `src/pages/search-index.json.ts`
  - Struktureller Fix: bei Akteuren mit `fulltext: true` fließt jetzt
    zusätzlich der rohe Markdown-Body ins Snippet. Ohne diesen Fix
    wären Detail-Inhalte (Trusted Flagger, Statistiken, Zitate) über
    die Site-Suche unsichtbar geblieben. Wirkt rückwirkend auch für
    Atlantic Council, ISD, EDMO, SMC, Amadeu Antonio, Correctiv,
    dpa-Faktencheck und Internews.

Verifikation im Build-Output: Suche nach „REspect", „Trusted Flagger",
„Baden-Württemberg", „Jugendstiftung", „Task-Force", „Löschbitten"
und „Phänomenbereichen" liefert jetzt den korrekten Treffer.

### 28.7.2026 – Leser-Korrektur (Bargeld-Satz)

Backup-Tag: `backup-pre-thomas-seng-fix-20260728-205132`

Eingeflossene Mail:

- **Fwd: Wk** (28.7., 20:46) – Norbert leitet eine Leser-Mail von
  Thomas Seng weiter: unter /recherchen in der Kap.-6-Frage zur
  Teile-und-herrsche-Strategie stand ein sprachlich verunglückter
  Satz.

Umgesetzt:

- `src/data/recherchen.ts`, Recherche
  `teile-und-herrsche-gegenmassnahmen`: erster Hebel korrigiert.
  Vorher: „Bargeld benutzen, statt sich auf digitale Spuren zu
  verlassen". Neu: „Bargeld benutzen, statt digitale Spuren zu
  hinterlassen." Fehler stammt aus meiner Runde-3-Formulierung
  vom 25.5.

Suchindex wird beim Build automatisch aktualisiert (Snippet
verifiziert).

### 20.7.2026 – Runde 16 Nachschlag (Aufmacherbild dTeam)

Backup-Tag: `backup-pre-norbert-runde17-20260720-222636`

Eingeflossene Mail:

- **Re: Wahrheitskomplex** (20.7., 10:12) – Norbert schickt vom
  Chiemsee ein Bildvorschlag als Aufmacher für die dTeam-Karte
  („Stöcker square.png"), plus Link zum Original-Spiegel-Artikel
  als Fallback.

Umgesetzt:

- Bild als `public/faktencheck-thumbs/spiegel-stoecker-dteam.jpg`
  eingebaut (656×447, wird durch den 16:9-Container mit
  `object-cover` leicht zugeschnitten). `thumbOverride` in der
  Karte explizit gesetzt.

### 18.7.2026 – Norbert-Runde 16 (Chronik + Stöcker-dTeam, 18.7.)

Backup-Tag: `backup-pre-norbert-runde4-20260718-100710`

Eingeflossene Mail:

- **Wahrheitskomplex** (18.7., 10:01) – zwei Ergänzungen vor Norberts
  Abfahrt Richtung Chiemgau: ein Chronik-Eintrag zur
  Nachrichtendienstreform und ein Faktenchecker-Check zur
  Spiegel/FAZ/t-online-Serie zum dTeam.

Umgesetzt:

- **Chronik**
  - Neuer Eintrag 5.7.2026: „Gesetz zur Nachrichtendienstreform: Mit
    BND und Verfassungsschutz gegen aufmüpfige Publizisten und
    Parteien". Themen: DSA & NetzDG, Hass und Hetze. Häring-Link auf
    den Tiefenartikel.
- **Faktenchecker-Check**
  - Neue Karte „Spiegel, FAZ und t-online betätigen sich als heimliche
    Verkündungsorgane der Geheimdienste" (13.7.2026). Vorspann aus
    Norberts Zusammenfassung, Themen: Ukraine & NATO, Wahlen.
    Faktenchecker-Feld: „Spiegel / FAZ / t-online". Kein Aufmacherbild
    angehängt, Karte nutzt bis auf Weiteres den typografischen
    Fallback.

Suchindex ist mit beiden Einträgen automatisch bestückt
(Build-Output verifiziert).

### 11.7.2026 – Norbert-Runde 15 (Chronik-Paket + Correctiv, 10.7.)

Backup-Tag: `backup-pre-norbert-runde15-20260711-225037`

Eingeflossene Mail:

- **Wahrheitskomplex.de** (10.7., 15:30) – Norberts gebündeltes Update
  mit Chronik-Ergänzungen, Correctiv-Porträt-Ergänzung und zwei
  Häring-Artikeln, die er im „Neues"-Bereich sehen wollte.

Umgesetzt:

- **Correctiv-Porträt** ([`src/content/actors/correctiv.md`](src/content/actors/correctiv.md)):
  Neuer Absatz zwischen Geheimplan-Absatz und Steckbrief eingefügt.
  Er beschreibt die Bühnen-Nachverwertung durch Berliner Ensemble und
  Schauspiel Köln (Kay Voges), die 5-Jahres-Kooperation und das
  EU-geförderte Truth-on-Stage-Projekt der European Theatre Convention.
  Ein fehlendes Komma („Zusammenarbeit um" → „Zusammenarbeit, um") in
  Norberts Vorlage stillschweigend ergänzt.
- **Chronik**: sechs neue Einträge in [`src/data/chronik.ts`](src/data/chronik.ts):
  - 2025-09-10 DE: Schauspiel Köln und Correctiv vereinbaren
    langfristige Kooperation.
  - 2026-03-30 EU: Truth on Stage (TRUST), EU-gefördertes
    Journalismus-Theater-Projekt vorgestellt. Mit Thumb aus Härings
    Aufmacher-Bild.
  - 2026-06-18 INT: Faktencheckerbranche beklagt auf der GlobalFact
    2026 ihren Niedergang.
  - 2026-06-23 UK: Britische Regierung stellt Pläne für verpflichtende
    Priorisierung von Public-Service-Medien vor.
  - 2026-07-02 EU: EuGH erklärt gelegentliche Weiterverbreitung von
    RT-Beiträgen durch Privatpersonen zur Straftat. Thumb aus Norberts
    Anhang (Saarland-Beschlagnahme-Screenshot).
  - 2026-07-06 DE: INSA-Umfrage zur Meinungsfreiheit.
- **Duplikat**: Norberts Vorschlag „26.5.2026 Landesmedienanstalten
  Stempel" war bereits als Runde-4-Eintrag drin, nicht dupliziert.
- **„Neues"-Vorschläge** (truth-on-stage, eugh-rtdeutsch): zunächst nur
  als Chronik-Einträge angelegt. Nach Ralph-Sorgfaltsprüfung nachgezogen
  (siehe unten), damit sie wie von Norbert gewünscht im „Neues"-Karussell
  auf der Startseite auftauchen.

#### Nachschlag: Featured-Chronik-Einträge im „Neues"-Karussell

Backup-Tag: `backup-pre-norbert-runde15b-20260711-234047`

Norbert hatte die zwei Häring-Artikel unter „Neues aus dem Wahrheits-
komplex" verortet, also im Karussell auf der Startseite. Die erste
Umsetzung als reine Chronik-Einträge hatte sie nicht dorthin gebracht.
Nachgezogen:

- **Schema-Erweiterung** in [`src/data/chronik.ts`](src/data/chronik.ts):
  Neues optionales Feld `featured: boolean` in `ChronikEintrag`.
  Markiert Einträge, die zusätzlich im „Neues"-Karussell erscheinen
  sollen.
- **Startseite** ([`src/pages/index.astro`](src/pages/index.astro)):
  Featured-Chronik-Einträge werden im „Neues"-Karussell vorne
  angepinnt, damit sie sicher in die Top 10 fallen, unabhängig von
  Datum. Das Chronik-Element bleibt zusätzlich im „Was seither geschah"-
  Block sichtbar (2 unterschiedliche Kontexte, keine Doppelung im selben
  Kontext).
- **Anwendung**: `featured: true` bei den zwei Einträgen 2026-03-30
  Truth-on-Stage und 2026-07-02 EuGH-RT-Deutsch.

### 28.6.2026 – Norbert-Runde 14 (Chronik + AAS + IFCN, 28.6.)

Backup-Tag: `backup-pre-norbert-runde14-20260628-211524`

Eingeflossene Mail:

- **Wahrheitskomplex** (28.6.) – Drei Kleinigkeiten zur Pflege:
  Chronik-Ergänzung, AAS-Schlussabsatz und das angekündigte
  Häring-Porträt zu IFCN.

Umgesetzt:

- **Chronik-Eintrag** 26.6.2026 DE „Landesmedienanstalt NRW droht Ben
  Berndt". Themen Hass und Hetze + DSA & NetzDG, Häring-Link auf den
  Tiefenartikel.
- **AAS-Porträt** ([`src/content/actors/amadeu-antonio-stiftung.md`](src/content/actors/amadeu-antonio-stiftung.md)):
  Letzten Absatz („Im Buch wird nicht die inhaltliche Stiftungsarbeit
  rekonstruiert, sondern die Geometrie ...") durch Norberts neue
  Formulierung ersetzt (Correctiv- und ARD-Faktenfinder-Personal aus
  AAS-Umfeld, ausgeweitete Antisemitismus-Definition). Zwei
  offensichtliche Tippfehler in Norberts Vorlage stillschweigend
  korrigiert: „zun Beispiel" → „zum Beispiel", „Antismeitismus" →
  „Antisemitismus".
- **IFCN-Porträt** ([`src/content/actors/ifcn.md`](src/content/actors/ifcn.md))
  jetzt als Volltext-Profil. `fulltext: true`, Häring-Text aus
  `spinnen-im-netz/ifcn-2/` als Body, `haeringLink` auf die neue URL
  umgestellt, Quellen-Liste um Härings Profil ergänzt. Damit hat IFCN
  eine eigene Detail-Seite unter `/portraits/ifcn`. Die Akteur-Zahl
  bleibt bei 20, das Karussell zeigt weiterhin die ersten 8 nach
  `order`.

### 23.6.2026 – Norbert-Runde 13 (Flyer zum Buch, 23.6.)

Backup-Tag: `backup-pre-norbert-runde13-20260623-200307`

Eingeflossene Mail:

- **Flyer** (23.6., 15:21) – Westend stellt einen Flyer zum Buch
  kostenlos zur Verfügung. Bestellung per Mail bei gruenhagen@westendverlag.de.

Umgesetzt in [`src/pages/buch.astro`](src/pages/buch.astro):

- **Neuer „Flyer zum Buch"-Block** am Ende der `/buch`-Seite vor dem
  Disclaimer. Norberts Originaltext eins zu eins übernommen, der
  Maillink öffnet eine vorausgefüllte Bestellnachricht (Subject „Flyer
  Der Wahrheitskomplex").
- **Vorder- und Rückseite** als Vorschau-Bilder nebeneinander angezeigt:
  `public/buch-flyer-vorderseite.jpg` und `public/buch-flyer-rueckseite.jpg`
  (jeweils 315×453 px aus Norberts Mail).
- **Flyer als PDF zum direkten Download** zusätzlich angeboten:
  `public/buch-flyer-wahrheitskomplex.pdf` (388 KB, Original aus Norberts
  Mail).

### 22.6.2026 – Norbert-Runde 12 (EDMO + 3 Chronik-Einträge, 21.6.)

Backup-Tag: `backup-pre-norbert-runde12-20260622-120654`

Eingeflossene Mail:

- **Wahrheitskomplex.de** (21.6., 19:58) – Norbert meldet zwei
  EDMO-Korrekturen und drei neue Chronik-Einträge (zwei Mai, einer Juni).

Umgesetzt:

- **EDMO-Aufgabenliste lesbar**: Die Bullet-Liste in EDMOs „Aufgaben"-
  Abschnitt war zwar als `<ul><li>` korrekt gerendert, der Tailwind-
  Default `list-style: none` ließ die Bullets aber verschwinden. Fix
  in [`ActorDetail.astro`](src/components/ActorDetail.astro): die
  slot-Section bekommt einheitliches Styling für `ul`/`ol`/`h2`/`h3`/
  `blockquote`. Wirkt rückwirkend für alle Akteurs-Profile, die solche
  Elemente im Body verwenden.
- **„slovakische" / GLOBSEC**: Den von Norbert markierten Tippfehler
  haben wir nicht auf unserer Seite, der GLOBSEC-Absatz wurde in
  Runde 9B beim Kürzen des Häring-Texts ohnehin ausgelassen. Norbert
  in der Antwortmail darauf hingewiesen, dass der Fehler nur auf
  norberthaering.de/spinnen-im-netz/edmo/ steht.
- **Drei neue Chronik-Einträge** in [`src/data/chronik.ts`](src/data/chronik.ts):
  - 2026-05 DE „Neudefinition von ‚hybrider Bedrohung': Regierungskritiker
    werden zu Staatsfeinden" (monat-genau, weil Norbert „Mai" sagt und
    sein Artikel erst vom 17.6. ist).
  - 2026-05-23 DE „Verfassungsschutz deklariert Kritik an Mächtigen als
    antisemitisch" (Häring-Artikel-Datum).
  - 2026-06-18 DE „Broschüre aus dem ver.di-Umfeld ruft Buchhändler und
    Verlage zum Boykott nicht genehmer Meinungen auf" (Häring-Artikel-
    Datum, Norberts Originaltitel übernommen).

### 15.6.2026 – Norbert-Runde 11 (§188 + Friedrich-Interview, 15.6.)

Backup-Tag: `backup-pre-norbert-runde11-20260615-124120`

Eingeflossene Mail:

- **Wahrheitskomplex** (15.6., 12:18) – Chronik-Ergänzung zum
  Justizministerbeschluss zu §188 plus neues Video-Interview mit Marc
  Friedrich.

Umgesetzt:

- **Chronik-Eintrag** 13.6.2026 DE „Justizminister wollen §188
  zurückstutzen". Themen Hass und Hetze + DSA & NetzDG. URL mit
  URL-Encoding für das §-Zeichen (`%C2%A7`).
- **Neues Video** „Sie entscheiden, was du denken darfst – Norbert
  Häring packt aus" (Marc Friedrich, 11.6.2026, 69 Min, YouTube-ID
  YcylSqzVTaI). Norberts Screenshot als Aufmacher unter
  `public/article-thumbs/marc-friedrich-haering-interview.jpg`.
  Datei: [`src/content/medien/marc-friedrich-haering-interview.md`](src/content/medien/marc-friedrich-haering-interview.md).

### 11.6.2026 – Norbert-Runde 10 (Meyen-Foto + Klick-Bug, 11.6.)

Backup-Tag: `backup-pre-norbert-runde10-20260611-063538`

Eingeflossene Mail:

- **Meyen und Links** (11.6., 06:18) – Foto von Michael Meyen für die
  Rezension plus ein UX-Bug auf der Startseite: „Die Links in den
  Karton von 'Neues aus dem WK' sind nicht aktiv. Die Links hinter den
  jeweiligen Überschriften schon."

Umgesetzt:

- **Aufmacher Meyen-Rezension**: Foto aus dem Anhang als
  `public/article-thumbs/freie-medienakademie-meyen-rezension.jpg`
  abgelegt (243×207 px). Die Rezension erscheint dadurch automatisch
  mit Bild in der `/im-gespraech`-Liste und im „Neues"-Karussell auf
  der Startseite.
- **Klick-Bug in [`src/components/UnifiedNewsCard.astro`](src/components/UnifiedNewsCard.astro)**
  gefixt: vorher hatte die Karte zwei separate `<a>`-Tags (einer um
  das Bild, einer um die Überschrift). Klicks auf Datum, Quellzeile
  oder leeren Raum landeten nirgends. Jetzt ist die ganze Karte ein
  einziger `<a>`-Tag, ein Klick irgendwo auf der Karte folgt dem Link.
- **Dasselbe Klick-Bug-Muster proaktiv auch in den anderen
  Karten-Komponenten gefixt** (Norbert hatte nur „Neues" angesprochen,
  aber das Muster war strukturell identisch). Verwendete Lösung:
  Stretched-Link-Pattern – der Titel-Link bekommt ein
  `::after`-Pseudoelement mit `absolute inset-0`, das die ganze Karte
  abdeckt. Sekundäre Links (z.B. „Im Porträt →" auf einer Faktencheck-Karte)
  sitzen mit `relative z-10` davor, bleiben also funktional.
  Geändert: [`FaktencheckCard.astro`](src/components/FaktencheckCard.astro),
  [`ActorCard.astro`](src/components/ActorCard.astro),
  [`MediaCard.astro`](src/components/MediaCard.astro). Auswirkung:
  Karten in „Faktenchecker-Check" (Startseite + `/faktenchecks`),
  auf der `/portraits`-Übersicht und auf `/im-gespraech` sind jetzt
  ebenfalls als Ganzes klickbar.

### 10.6.2026 – Norbert-Runde 9B (Häring-Porträts integrieren)

Backup-Tag: `backup-pre-norbert-runde9b-20260610-203402`

Direkt im Anschluss an Runde 9A. Umsetzung des großen Refactorings,
das Norbert in derselben Mail angestoßen hat: die 15 Häring-Tiefenporträts
von norberthaering.de/spinnen-im-netz/ werden direkt in die internen
Porträts auf wahrheitskomplex.de übernommen.

Umgesetzt:

- **15 Akteurs-Bodies durch Häring-Texte ersetzt**: correctiv, atlantic-council,
  institute-for-strategic-dialogue, edmo, science-media-center-germany,
  hateaid, newsguard, gdi, dfrlab, efcsn, casm-technology, dri, gadmo,
  soma, can. Die Härings Steckbriefe und Aktivitäts-Abschnitte sind
  Bestandteil des Bodies, der bestehende Schema-Steckbrief (Akteurstyp,
  Land, Gegründet, Finanzierung, Reichweite, Buch-Kapitel) bleibt in
  der Sidebar wie bisher.
- **fulltext: true** für die 10 Akteure, die vorher als Kurzporträt
  geführt waren (hateaid, newsguard, gdi, dfrlab, efcsn, casm-technology,
  dri, gadmo, soma, can). Jeder bekommt jetzt eine eigene Detail-Seite
  unter `/portraits/{slug}`. Die Site hat damit 18 Volltext-Profile
  (alle außer IFCN und Respect, die Norbert später nachreicht).
- **SMC-Porträt** `haeringLink` korrigiert: von `propaganda-zensur/science-media-center/`
  auf `spinnen-im-netz/snc/` (Norberts Originalpfad).
- **ActorPortraitCard** (`src/components/ActorPortraitCard.astro`):
  Karten-Link verweist jetzt immer intern auf `/portraits/{slug}`,
  nicht mehr extern auf `haeringLink`. Norbert: „Alle Links sollten dann
  auf die Porträts unter wahrheitskomplex.de/porträts zeigen." Der
  CTA-Text lautet einheitlich „Profil ansehen →".
- **Externe Häring-Links bleiben sichtbar** im aside-Block der
  Detail-Seite („Vertiefungen: Tiefenartikel auf norberthaering.de"),
  damit der Leser jederzeit zum Original wechseln kann.

Bewusst aufgeschoben: Die Steckbrief-Felder in der Sidebar (Schema-Felder
`finanzierung`, `reichweite` etc.) wurden NICHT durch Härings detailliertere
Steckbriefe ersetzt. Härings Steckbriefe sind heterogen strukturiert
(jeder Akteur hat andere Schlüssel) und passen nicht in ein einheitliches
Schema. Sie sind als `## Steckbrief`-Section im Body sichtbar, damit
nichts verloren geht. Falls Norbert die Sidebar-Variante komplett raus
will, kann das in einer Folge-Runde geschehen.

### 10.6.2026 – Norbert-Runde 9A (große Mail, 10.6.)

Backup-Tag: `backup-pre-norbert-runde9a-20260610-185841`

Eingeflossene Mail:

- **Wahrheitskomplex.de** (10.6., 16:09) – Norberts umfangreichste Mail
  bisher. Chronik-Ergänzungen, neue Meyen-Rezension, mehrere Korrekturen
  an den Porträts (AAS, EDMO, „Stellungnahme"-Feld raus, doppelter
  Porträt-Strang vereinheitlichen), neues IFCN-Porträt sowie eine
  geänderte Zählung im schwarzen Kasten.

Runde 9A deckt die kleineren und mittleren Punkte ab. Das größere
Refactor (Häring-Porträt-Texte für 15 Akteure in die wahrheitskomplex.de-
Porträts übernehmen, Steckbrief in die Seitenleiste verschieben) folgt
in Runde 9B.

Umgesetzt:

- **Chronik** in [`src/data/chronik.ts`](src/data/chronik.ts):
  - Neuer Eintrag 31.5.2026 DE „Tichys juristischer Sieg gegen die
    Schlapphüte", Themen Ukraine & NATO + Hass und Hetze.
  - Neuer Eintrag 5.6.2026 DE „Stadtbücherei Münster nimmt Buch, vor
    dem es nicht mehr warnen darf, aus dem Leihprogramm", Thema Hass
    und Hetze.
  - Beim Westend-Eintrag (26.5.2026) wurde das Ulrike-Herrmann-Foto
    inkl. `imageCredit` entfernt (Norbert: „könnte man vielleicht
    rausnehmen"). Die Datei `public/chronik-thumbs/westend-offener-brief.jpg`
    bleibt vorerst im Repo, falls die Entscheidung später anders ausfällt.
- **Neue Rezension** „Der Wahrheitskomplex" von Michael Meyen auf der
  Freien Akademie für Medien & Journalismus (4.6.2026), Pullquote: „In
  Sachen Recherche macht Norbert Häring niemand etwas vor. In keinem
  anderen Buch gibt es eine solche Fülle an Material zum Thema."
  Datei: [`src/content/medien/freie-medienakademie-meyen-rezension.md`](src/content/medien/freie-medienakademie-meyen-rezension.md).
- **AAS-Porträt** ([`src/content/actors/amadeu-antonio-stiftung.md`](src/content/actors/amadeu-antonio-stiftung.md)):
  „Beratet Bundes- und Landesregierungen" aus `reichweite` gestrichen
  (Norbert: fehlerhaft, keine Korrektur-Vorlage geliefert).
- **EDMO-Porträt** ([`src/content/actors/edmo.md`](src/content/actors/edmo.md)):
  `kurzbeschreibung` auf Norberts Wortlaut umgestellt („Instituten,
  Unternehmen, Faktencheckern und anderen NGOs"), „Behörden" raus.
- **„Stellungnahme"-Feld komplett entfernt** aus dem Akteurs-Schema und
  aus allen 8 Porträt-Dateien, die es hatten. Norbert: „Wort erweckt
  den falschen Eindruck, es wären explizite Stellungnahmen auf Anfrage."
  Geändert: [`src/content.config.ts`](src/content.config.ts),
  [`src/components/ActorDetail.astro`](src/components/ActorDetail.astro),
  [`src/pages/portraits/[slug].astro`](src/pages/portraits/[slug].astro)
  und die 8 betroffenen `.md`-Dateien.
- **Neues IFCN-Porträt** als 20. Akteur,
  [`src/content/actors/ifcn.md`](src/content/actors/ifcn.md). Erstmal
  als Kurzporträt (`fulltext: false`); Norbert hat angekündigt, das
  selbst zu überarbeiten, sobald er mit AAS, dpa, Respect und Internews
  durch ist.
- **Startseite-Karussell**: Headline-Zähler zeigt jetzt
  `allActors.length` statt nur die `fulltext`-Akteure (also „20" statt
  „8"). Der schwarze Kasten am Ende des Karussells (vormals
  `SpinnenImNetzCard`, jetzt eine interne Brücke):
  - Text auf „N weitere Porträts auf wahrheitskomplex.de" umgestellt,
    Zähler dynamisch aus `allActors.length − actors.length` berechnet
    (aktuell 12).
  - Link zeigt jetzt auf [`/portraits`](src/pages/portraits/index.astro),
    nicht mehr nach norberthaering.de. Damit ist Norberts „zwei
    konkurrierende Stränge"-Punkt für diese Stelle gelöst.

Offen für Runde 9B (Häring-Porträt-Texte für die 15 Akteure mit
Tiefenartikel auf norberthaering.de/spinnen-im-netz, Steckbrief in die
Seitenleiste, alle weiteren Porträt-Links auf eigene Seite zeigen lassen).

#### Nachschlag (4 Punkte, nach Sorgfalts-Review)

- **AAS-„Vollständiges Porträt"-Link** war Norberts erster konkret
  benannter Bug („zeigt auf Porträt-Übersichtsseite, da es das Porträt
  auf norberthaering.de noch nicht gibt"). `haeringLink` ist aus
  `amadeu-antonio-stiftung.md` entfernt. Die ActorPortraitCard zeigt
  jetzt für AAS „Profil ansehen →" und führt auf die interne Seite.
  Der Häring-Finanzierer-Artikel bleibt im `quellen`-Block erhalten.
- **Dieselbe Behandlung** für `dpa-faktencheck.md`,
  `internews-earth-journalism-network.md` und `respect.md`. Norbert
  nennt diese 4 explizit als Akteure ohne eigenständiges
  Häring-Porträt auf norberthaering.de. Die Häring-Tiefenartikel
  bleiben jeweils im `quellen`-Block bzw. (bei respect) in einer
  künftigen Erweiterung durch Norbert ergänzbar.
- **„Stellungnahme"-Erwähnung in [`src/pages/ueber.astro:74`](src/pages/ueber.astro:74)**
  entfernt. Norberts Begründung gegen das Wort gilt überall, nicht nur
  in den Porträt-Karten.

### 4.6.2026 – Norbert-Runde 8 (1 E-Mail, 4.6.)

Backup-Tag: `backup-pre-norbert-runde8-20260604-133801`

Eingeflossene Mail:

- **Wahrheitskomplex.de** (4.6., 11:14) – Zwei neue Beiträge: ein
  Faktencheck zur dpa und ihr „Wahl-Prebunking"-Whitepaper, plus die
  Videoaufzeichnung einer Autorenlesung bei den Frankfurter
  FriedensGesprächen.

Umgesetzt in dieser Runde:

- **Neuer Faktencheck** „Nachrichtenagentur dpa veröffentlicht
  Anleitung zur vorsorglichen Diskreditierung von Kritik an Wahlen"
  (dpa, 3.6.2026, Themen Wahlen + DSA & NetzDG, summary-Variante).
  Aufmacher: Bildschirmfoto-Anhang als
  `public/faktencheck-thumbs/dpa-wahl-prebunking.jpg`.
  Datei: [`src/content/faktenchecks/dpa-wahl-prebunking.md`](src/content/faktenchecks/dpa-wahl-prebunking.md).
- **Neuer Vortrag** „Autorenlesung „Der Wahrheitskomplex""
  (Frankfurter FriedensGespräche, 2.6.2026, 76 Min). Erster Eintrag
  mit `type: vortrag` und `host: Norbert Häring` (Lesender statt
  Interviewer). Thumb: YouTube-Auto-Bild über `youtubeId`,
  abgelegt als `public/yt-thumbs/cPsTgxiShmk.jpg`.
  Datei: [`src/content/medien/frankfurter-friedensgespraeche-lesung.md`](src/content/medien/frankfurter-friedensgespraeche-lesung.md).

### 1.6.2026 – Service-Notiz-Feld + AUF1-Hinweis sauber positionieren

Ralph-Hinweis nach Runde 7: Norberts „Interview ab Minute 13:30" steckte
zunächst im `pullquote`, das in der MediaCard mit Anführungszeichen und
kursiv gerendert wird, also wie ein Zitat. Service-Info passt nicht
ins Zitat-Gewand.

Umgesetzt:

- **Schema-Erweiterung** in [`src/content.config.ts`](src/content.config.ts):
  Neues optionales Feld `note` für die `medien`-Collection. Gedacht
  für kurze Service-Notizen (Zeitmarken, Paywall-Workarounds u.ä.),
  ausdrücklich kein Zitat-Stil.
- **Rendering** in [`src/components/MediaCard.astro`](src/components/MediaCard.astro):
  `note` wird unter dem Pullquote als kleiner accent-farbiger Absatz
  ohne Anführungszeichen gerendert.
- **AUF1-Eintrag** auf das neue Feld umgestellt: Pullquote raus, der
  13:30-Hinweis steht jetzt im `note`-Feld.
- **Suchindex** in [`src/pages/search-index.json.ts`](src/pages/search-index.json.ts):
  `note` ins Snippet aufgenommen, damit der Hinweis auch über die
  Site-Suche gefunden wird.

### 1.6.2026 – Norbert-Runde 7 (1 E-Mail, 31.5. Abend)

Backup-Tag: `backup-pre-norbert-runde7-20260601-084832`

Eingeflossene Mail:

- **Re: Wahrheitskomplex.de** (31.5., 22:30) – Norbert stimmt der
  Aufnahme des AUF1-Interviews zu („sehe das mit Auf1 auch so") und
  bittet um den vorgeschlagenen Hinweis auf den Interview-Start.
  Zusätzlich liefert er einen konkreten Vorspann für den
  APA-Rotoren-Faktencheck nach.

Umgesetzt in dieser Runde:

- **Neues Video** „Der Wahrheitskomplex – das System hinter Zensur &
  Meinungsmacht" (Thomas Eglinski, AUF1, 30.5.2026). Themen: Ukraine
  & NATO, DSA & NetzDG. Pullquote weist darauf hin, dass das Interview
  mit Häring bei Minute 13:30 startet. Aufmacher: `Auf1.png` aus
  Norberts Mail vom 31.5. Vormittag, als
  `public/article-thumbs/auf1-eglinski-interview.jpg` abgelegt.
  Datei: [`src/content/medien/auf1-eglinski-interview.md`](src/content/medien/auf1-eglinski-interview.md).
- **APA-Rotoren-Faktencheck** auf Norberts Vorspann umgestellt
  (`summary` statt der drei Blöcke). Karte zeigt jetzt seine
  zusammenfassende Wertung als kompakte Form, analog zu
  dpa-gerichtsurteil und pistorius-faktenfuchs.
  Datei: [`src/content/faktenchecks/apa-rotoren.md`](src/content/faktenchecks/apa-rotoren.md).

### 31.5.2026 – Doppelung Faktenchecks auf der Startseite

Norbert-Hinweis kurz nach Runde 6: „Den APA-Rotoren-Beitrag haben wir
zweimal auf der Seite." Stimmte: auf der Startseite tauchte jeder
Faktencheck einmal im oberen „Neues aus dem Wahrheitskomplex"-Karussell
und einmal im darunter liegenden „Faktenchecker-Check"-Karussell auf.

Fix in [`src/pages/index.astro`](src/pages/index.astro): Faktenchecks
sind aus dem `newsFeed` für das Top-Karussell entfernt, analog zu den
Chronik-Einträgen, die seit längerer Zeit schon aus demselben Grund
ausgeschlossen sind. Das Top-Karussell zeigt jetzt nur noch Medien
(Videos, Podcasts, Interviews, Rezensionen). Faktenchecker-Check und
Chronik haben ihre eigenen Blöcke weiter unten.

### 31.5.2026 – Norbert-Runde 6 (1 E-Mail, 31.5.)

Backup-Tag: `backup-pre-norbert-runde6-20260531-141924`

Eingeflossene Mail:

- **Wahrheitskomplex.de** (31.5., 12:53) – Drei neue Beiträge
  (Matuschek-Rezension, APA-Rotoren-Faktencheck, Lapuente-Overton-Video)
  plus Chronik-Korrekturen: präzise Daten und Quellen-Links für drei
  Mai-Einträge, deren Reihenfolge in der Rendering-Ansicht durch das
  generische „2026-05" verrutscht war.

Umgesetzt in dieser Runde:

- **Neue Rezension** „Die privatisierte Inquisition" (Milosz Matuschek,
  Freischwebende Intelligenz, 31.5.2026). Themen: DSA & NetzDG, Hass
  und Hetze. Aufmacher: „Matuschek Panoptikum.png" aus der Mail.
  Datei: [`src/content/medien/freischwebende-matuschek-rezension.md`](src/content/medien/freischwebende-matuschek-rezension.md).
- **Neuer Faktencheck** „APA weist Vorwurf arglistiger Täuschung von
  Schülern zurück" (APA, 31.5.2026, Thema Klima, Drei-Block-Form).
  Aufmacher: „Rotorblätter.png" aus der Mail.
  Datei: [`src/content/faktenchecks/apa-rotoren.md`](src/content/faktenchecks/apa-rotoren.md).
- **Neues Video** „Wer lenkt das Internet, Herr Häring?" (Roberto De
  Lapuente, Overton Magazin, YouTube-ID `djWyHDn9mW8`). Themen: Ukraine
  & NATO, DSA & NetzDG. Thumb: „Overton-Video1.png" aus der Mail (mit
  Buch im Bild), als `public/yt-thumbs/djWyHDn9mW8.jpg` abgelegt.
  Datei: [`src/content/medien/overton-haering-internet-lenkung.md`](src/content/medien/overton-haering-internet-lenkung.md).
- **Chronik-Korrekturen** in [`src/data/chronik.ts`](src/data/chronik.ts):
  - WHO-Klima: `2026-05` → `2026-05-17`.
  - SPD, Grüne, Linke verlassen X: `2026-05` → `2026-05-04`, mit
    `sourceLink` auf tagesschau.de.
  - Weimer YouTube-Regulierung: `2026-05` → `2026-05-13`, mit
    `sourceLink` direkt auf welt.de (Originalbeitrag, wie Norbert
    gewünscht).
  - Damit stimmt auch die Reihenfolge in der gerenderten Chronik. Die
    drei Einträge hingen vorher fälschlich oben, weil die Datums-Pad-Logik
    `2026-05` zu `2026-05-31` ergänzt.

### 28.5.2026 – Norbert-Runde 5 (Kurzhinweis, 28.5.)

Kein Backup-Tag (einzelne Textkorrektur).

Eingeflossene Mail:

- **Re: Wahrheitskomplex** (28.5.) – Korrekturhinweis: Auf der
  Recherchen-Seite stand in der Unterzeile „im Porträts der Akteure",
  Überbleibsel der Umbenennung Atlas → Porträts.

Umgesetzt:

- [`src/pages/recherchen.astro:22`](src/pages/recherchen.astro:22):
  „im Porträts der Akteure" → „in Porträts der Akteure" (Norberts
  Formulierung übernommen).

### 27.5.2026 – Norbert-Runde 4 (1 E-Mail, 27.5.)

Backup-Tag: `backup-pre-chronik-mai26-20260527-164427`

Eingeflossene Mail:

- **Wahrheitskomplex** (27.5., 10:48) – Zwei neue Tiefenartikel für die
  Chronik (Landesmedienanstalten-Stempel und Westend-Boykott durch
  32 frühere Autoren) plus Bitte, das Berliner-Zeitung-Interview
  wegen Paywall zu entfernen.

Umgesetzt in dieser Runde:

- **Chronik um zwei Einträge erweitert** (`src/data/chronik.ts`):
  - 26.5.2026, DE: „Landesmedienanstalten wollen Stempel für
    ‚verbreitungsfähige' Inhalte vergeben" mit Härings Befund als
    Zuspitzung und Screenshot aus dem Diskussionspapier als Thumb.
  - 26.5.2026, DE: „Westend-Verlag gerät ins Visier der Selbstgerechten"
    zum offenen Brief von 32 früheren Westend-Autoren. Bild: Ulrike
    Herrmann (Wikimedia Commons, CC BY-SA 2.0, boellstiftung).
- **Chronik-Schema erweitert**: neue optionale Felder `imageCredit`
  und `imageCreditUrl` in `ChronikEintrag`, gerendert als
  `<figcaption>` unter dem Thumb in `TimelineEvent.astro`. Dadurch
  wird der bislang nicht angezeigte WHO-Thumb auf der Chronik-Seite
  jetzt ebenfalls sichtbar.
- **Berliner-Zeitung-Interview entfernt**
  („Wie EU und Militär heimlich die Meinungskontrolle organisieren",
  Francesco Becchi, 6.5.2026). Norbert: „Das Interview in der
  Berliner Zeitung kann gern raus. Wenn sie auf eine Paywall treffen,
  finden die Leute das nicht so toll."
  Gelöscht: `src/content/medien/berliner-zeitung-becchi-interview.md`
  und der dazugehörige Aufmacher unter `public/article-thumbs/`.

### 25.5.2026 – Norbert-Runde 3 (2 E-Mails, 25.5.)

Backup-Tag: `backup-pre-norbert-runde3-20260525-121313`

Eingeflossene Mails:

- **Re: Was ist Wahrheit?** (25.5., 11:01) – Lob für die Site,
  Schlusstext-Vorschlag für /faktenchecks, Häring-Funktion-Zusatz
  für /ueber, Hinweis zu Klaus Tschira Stiftung, Korrekturen für die
  Buch-Seite (Tippfehler Kap. 1, Akteure und Recherchefragen für
  Kap. 4 und Kap. 6).
- **Foto** (25.5., 11:49) – Aufmacher-Foto für den
  Tagesschau-Vitamin-D-Faktencheck.

Umgesetzt in dieser Runde:

- **Faktenchecker-Check (Karte Vitamin D)**
  - Von Norbert gesandtes Foto als
    `public/faktencheck-thumbs/tagesschau-vitamin-d.jpg` eingebaut.
- **/faktenchecks Schlusstext**
  - Vorigen Erläuterungstext „Wir verkürzen für die Karten-Form …"
    durch Norberts knappere Formulierung ersetzt: „Diese
    Faktenchecker-Checks ergänzen die im Buch angeführten Beispiele.
    Sie stammen von der Website norberthaering.de."
- **/ueber**
  - Zusatz angefügt: „Dasselbe gilt für die parteipolitische Funktion
    von Norbert Häring."
- **Porträts**
  - Klaus Tschira Stiftung als eigenständiger Akteur entfernt
    (`src/content/actors/klaus-tschira-stiftung.md`). Norbert: „Zur
    Klaus Tschira Stiftung weiß ich nicht viel zu sagen. Stiftungen
    wollte ich eigentlich nicht porträtieren." Die Erwähnung der KTS
    bleibt in der Finanzierungsangabe des Science Media Center und
    im Kurz-Glossar erhalten.
- **Buch-Seite**
  - Kapitel 1 abstract: Schreibweise korrigiert – „Eingenorden" →
    „Einnorden".
  - NewsGuard bekommt `buchKapitel: "Kapitel 4"`, sodass die Karte
    in der „Akteure im Porträt"-Spalte von Kapitel 4 erscheint.
  - Vier neue Recherchefragen ergänzt – zwei für Kap. 4 (WHO/Wikipedia
    und WHO/UN-Influencer), zwei für Kap. 6 (Digitalisierung/Zentrali-
    sierung/Meinungskontrolle und Teile-und-herrsche-Gegenmaßnahmen).

Nachgezogen:

- freistattsmart.de wird statt als Akteur als externer Link in einer
  neuen „Weiterführend"-Spalte unter Kapitel 6 aufgeführt. Dazu hat
  das `Kapitel`-Schema in `src/data/buch.ts` ein optionales Feld
  `weiterfuehrend?: Array<{label, url, beschreibung?}>` bekommen. Das
  Akteur-Schema bleibt sauber für Wahrheitskomplex-Kritik reserviert.

### 25.5.2026 – Norbert-Runde 2 (5 E-Mails, 23.5.–24.5.)

Backup-Tag: `backup-pre-norbert-runde2-20260524-235131`

Eingeflossene Mails:

- **zwei weitere Begriffe und mehr** (23.5., 11:41) – Antisemitismus
  und Prebunking als Glossar-Volltexte; UI-Bitten zu „Was ist …",
  NGO-Kacheln, Buchcover-Position und externen Links.
- **Was ist Wahrheit?** (23.5., 14:35) – Volltext „Wahrheit" mit Bitte
  als erster Karte.
- **Faktencheck-Anläufe** (23.5., 17:56) – sieben harmonisierte
  Vorspänne (vier davon zur Streichung markiert).
- **Faktenchecker-Checks, dpa und Impressum** (24.5., 14:35) – neuer
  dpa-Akteurstext mit Anteilseigner-Konflikt, EDMO und Staatsgeld,
  Anläufe für drei Faktencheck-Checks, Überschriften-Vorschläge,
  Impressum-Zusatz.
- **Re: Was ist Wahrheit?** (24.5., 17:02) – Bestätigung des
  Über-uns-Texts, Hinweise zur Achgut-Bildquelle für die
  dpa-Gericht-Karte und ZDF-Nordstream-Foto im Anhang.

Umgesetzt in dieser Runde:

- **Faktenchecker-Check (Karten)**
  - Dachzeile jeder Karte von „Faktencheck" auf „Faktenchecker-Check"
    umbenannt (FaktencheckCard.astro).
  - ZDF-Nordstream-Aufmacher: von Norbert gesandtes PNG als
    `public/faktencheck-thumbs/zdf-nordstream.jpg` eingebaut.
  - dpa-Gericht-Karte: Buch Kap. 1 als zusätzliche Quelle ergänzt
    (Achgut-Hochwasser-Bild war bereits als Aufmacher gesetzt).
  - Vier redundante Stubs entfernt: correctiv-anti-journalisten,
    correctiv-nanolipide, spahn-wieler-faktenchecker,
    zdf-nordstream-sabotage (durch zdf-nordstream ersetzt).
- **Glossar**
  - „Was ist …?" → „Was ist …" auf der Detail-Seite (`/glossar/[slug]`)
    und in der Glossar-Übersicht. Das Fragezeichen steht nur noch
    einmal hinter dem Begriff selbst, nicht mehr zusätzlich in der
    Dachzeile.
- **Externe Links**
  - Auf Anregung von Norberts Grafiker bekommen alle externen Verweise
    im gesamten Repo (FaktencheckCard, UnifiedNewsCard, TimelineEvent,
    ActorCard, ActorDetail, BookSection, Footer, RechercheCard,
    MediaCard, SpinnenImNetzCard, FactWeek, NewsletterForm, pages/*)
    zusätzlich zu `rel="noopener"` ein `target="_blank"`, damit der
    Leser nicht aus der Begleitseite herausfällt.

Bestätigt als bereits umgesetzt (keine Aktion in dieser Runde nötig):

- dpa-Faktencheck-Akteur (Anteilseigner / EDMO / Staatsgeld / Facebook
  News) – Text entspricht Norberts neuer DOCX-Version 1:1.
- Drei „neue" Faktencheck-Karten: Pflanzensprengstoff,
  Tagesschau-Ganser/Guérot, ARD-Merz – Karten und Vorspänne sind
  bereits im Repo.
- Bestehende Überschriften – sind bereits in Norberts kürzeren,
  einheitlicheren Fassungen hinterlegt.
- Buchcover-Sektion ist auf der Startseite bereits ganz unten.
- „Neues"-Karussell zeigt für Faktenchecks `norberthaering.de`,
  nicht mehr AFP.
- Fundort-Schema „source →" (statt „bei source") ist in der
  UnifiedNewsCard bereits umgesetzt.
- Impressum-Zusatz „Etwaige Fehler werden auf Hinweis per Mail
  umgehend und anstandslos korrigiert" steht.
- Hybrides Eingreifteam hat bereits Buch Kap. 5 als Quelle.
- NGO-Kacheln in der /portraits-Übersicht sind durch CSS-Grid
  zeilenweise gleich hoch.

Offen / nicht in dieser Runde:

- Tombstone-Mechanismus im Auto-Sync gegen Wiederauferstehung
  gelöschter Faktenchecks.
- Drittes Glossar-Stichwort (Bringschuld Norbert).
- Karussell-Höhen-Sync nach Pages-Deploy visuell bestätigen.

### 24.5.2026 – Norbert-Sammel-Runde (5 E-Mails, 20.5.–22.5.)

Backup-Tag: `backup-pre-cleanup-20260524-222335`

Eingeflossene Mails:

- **Wahrheitskomplex Umzug** (20.5.) – initiale Feedback-Runde zu
  NGO-Porträts, Dachzeilen, Chronik und Faktenchecks.
- **P.s.** (21.5.) – Kanada-Eintrag für die Chronik
  (norberthaering.de/propaganda-zensur/kanadas-armee-covid).
- **Re: 🎉** (21.5.) – Glossar-Vorschlag „Meinungsfreiheit".
- **Chronik und Verlinkungen** (22.5., 09:29) – Footer-Text für die
  Chronik, Frage nach Inline-Quellenlinks im Volltext.
- **Re: 🎉** (22.5., 09:47) – Leseprobe-Hinweis, Bedenken zum Begriff
  „Atlas".
- **Re: 🎉** (22.5., 19:43) – Volltext „Kognitive Kriegsführung".

Umgesetzt in dieser Runde:

- **Chronik**
  - Themen-Schlagwörter und Region-Pill je Eintrag entfernt
    (`compact=true`), Description ausgeblendet — entsprechend Norberts
    „ohne magere Unterzeile und Schlagwörter".
  - Link zur laufenden Chronik-Fortsetzung von oben nach unten unter den
    letzten Eintrag verschoben.
  - Norberts Hinweis-Satz aus der zweiten Buchauflage als Footer ergänzt:
    „Weitere Aktualisierungen und Links zu den Quellen für diese
    Aktualisierung finden Sie auf norberthaering.de/wahrheitskomplex".
- **Porträts**
  - Übersicht: Kategorie-Dachzeile aus den NGO-Karten entfernt, Land
    bleibt als kompakte Verortung oben rechts.
  - Detail-Seite: Dachzeile auf typspezifisches „NGO im Porträt:" /
    „Faktenchecker im Porträt:" / „Behörde im Porträt:" etc. gemäß
    Norberts Vorschlag in der Re-🎉-Mail.

Nicht in dieser Runde umgesetzt (offen / klärungsbedürftig):

- Visuelle Bestätigung des Karussell-Höhen-Sync (letzter Push: 418e590).
- Aufräumen der offenen Pull Requests
  (Cloudflare-Worker-Reste, Auto-Sync-Vorschläge).
- Tombstone-Mechanismus im Auto-Sync gegen Wiederauferstehung
  gelöschter Faktenchecks.

### Davor

Frühere Runden sind ausschließlich im Git-Log nachvollziehbar. Tag-Backups
existieren ab dieser Runde.
