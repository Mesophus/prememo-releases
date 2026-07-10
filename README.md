<!-- Install guide for the PUBLIC releases repo (Mesophus/prememo-releases). Maintained here in
     the private source repo (docs/release/README-releases.md) and copied over BY HAND as that
     repo's README.md whenever it changes — releaseCommitish: main points release tags at it. -->

# Prememo

**Bibelverse dauerhaft auswendig lernen — mit einem Gedächtnis-Algorithmus statt Karteikasten.**
Prememo plant jede Wiederholung genau dann, wenn du einen Vers gerade zu vergessen beginnst
(Spaced Repetition, FSRS). Läuft komplett lokal auf deinem Rechner — keine Konten, keine Cloud.

**Memorize Bible verses for good — scheduled by a memory algorithm, not a card box.**
Prememo schedules every review right when you are about to forget (spaced repetition, FSRS).
Runs entirely on your machine — no accounts, no cloud.

---

## Download

Neueste Version / latest version: **[Releases → Latest](../../releases/latest)**

| System | Datei / file |
|---|---|
| macOS (Apple Silicon **und** Intel) | `Prememo_x.y.z_universal.dmg` |
| Windows 10/11 | `Prememo_x.y.z_x64-setup.exe` |

---

## Installation — macOS

1. `.dmg` öffnen und **Prememo in den Ordner „Programme“ (Applications) ziehen**.
   Das ist wichtig: Nur aus dem Programme-Ordner heraus funktioniert das automatische Update
   zuverlässig (macOS startet Apps von anderen Orten in einem Schutzmodus, der Updates blockiert).
2. Beim **ersten Start** meldet macOS, die App stamme von einem „nicht verifizierten Entwickler“
   und wurde nicht geöffnet — das ist zu erwarten, die App ist (noch) nicht von Apple signiert:
   - **Systemeinstellungen → Datenschutz & Sicherheit** öffnen,
   - nach unten scrollen bis zum Hinweis zu Prememo,
   - **„Dennoch öffnen“** klicken und bestätigen.
3. Das ist nur beim ersten Start nötig. Updates installieren sich danach ohne diesen Umweg.

*English:* Open the `.dmg` and **drag Prememo into the Applications folder** (required — self-update
only works reliably from there). On first launch macOS will refuse the unsigned app: go to
**System Settings → Privacy & Security**, scroll down, click **“Open Anyway”**, confirm. First
launch only; updates won't ask again.

## Installation — Windows

1. `…-setup.exe` starten.
2. Der **SmartScreen**-Dialog („Der Computer wurde durch Windows geschützt“) erscheint, weil die
   App nicht kommerziell signiert ist: **„Weitere Informationen“ → „Trotzdem ausführen“** klicken.
3. Dem Installationsassistenten folgen — fertig.

*English:* Run the `…-setup.exe`. When **SmartScreen** appears (“Windows protected your PC”),
click **“More info” → “Run anyway”**, then follow the installer.

---

## Automatische Updates / Auto-updates

- Prememo prüft **beim Start** leise, ob es eine neue Version gibt (die einzige
  Netzwerkverbindung der App — ein Blick auf dieses GitHub-Repository).
- Gibt es eine, kannst du sie **mit einem Klick herunterladen und installieren**; die App startet
  danach neu. Unter Windows läuft die Installation still im Hintergrund durch.
- Manuell prüfen: **Einstellungen → „Nach Updates suchen“**.
- Jedes Update ist **kryptografisch signiert**; die App installiert nur Updates, deren Signatur
  zum eingebauten Schlüssel passt.

*English:* Prememo quietly checks this repository for a new version at startup (the app's only
network access). One click downloads, installs, and relaunches (silent passive install on
Windows); manual check under **Settings → “Check for updates”**. Every update is
cryptographically signed — the app only installs updates matching its built-in key.

---

## Inhalt & Lizenz / Content & licensing

- Mitgelieferte Bibeltexte: **King James Version (KJV, Englisch)** und **Elberfelder 1905
  (Deutsch)** — beide **gemeinfrei** (public domain).
- **Eigene Übersetzung mitbringen:** Wer eine andere Übersetzung besitzt (ESV, NIV, Luther 2017, …),
  importiert sie direkt in der App — **Einstellungen → Übersetzungen** (USFM-Zip, CSV oder JSON;
  für PDF/EPUB gibt es einen eingebauten KI-Konvertierungs-Prompt). Importierte Texte bleiben
  lokal auf dem Gerät und werden von Updates nie angetastet.
- **Neun vorinstallierte Lernprogramme** (nur Bibelstellen-Listen, Texte kommen aus der gewählten
  Übersetzung): *Grundverse — die Kurve* (52 Wochen), *Psalm 23 — Vers für Vers*, *Die fünf Soli*,
  *Kleiner Westminster-Katechismus — Merkverse* (40 Einheiten) sowie die **Fighter-Verses-Sets 1–5
  (nach Truth78)** — als Referenzlisten, ohne Texte oder Materialien von Truth78. Dazu: eigene
  Pläne aus eingefügten Bibelstellen und Vers-für-Vers-Passagenpläne.
- Diese Veröffentlichung enthält **keine urheberrechtlich geschützten Übersetzungen**.

*English:* Bundled texts are the **King James Version** and the **Elberfelder 1905** — both
public domain. You can **import your own translation** in-app (Settings → Translations; USFM zip,
CSV or JSON, plus a built-in AI conversion prompt for other formats) — imports stay local and are
never touched by updates. **Nine pre-installed learning programs** ship as reference lists
(*Foundation Verses — The Curve*, *Psalm 23 — Verse by Verse*, *The Five Solas*, *Westminster
Shorter Catechism — Memory Verses*, and the **Fighter Verses sets 1–5, after Truth78** —
references only, none of Truth78's texts or materials), alongside custom reference plans and
verse-by-verse passage plans. This release contains **no copyrighted translations**.

## Privatsphäre / Privacy

Alle Daten (Verse, Lernstand, Statistiken) bleiben **lokal auf deinem Gerät**. Keine Konten,
keine Telemetrie, keine Cloud — die einzige Netzwerkverbindung ist die Update-Prüfung (siehe oben).

*English:* Everything stays **on your device**. No accounts, no telemetry, no cloud — the only
network call is the update check described above.

---

Fragen oder Probleme? / Questions or issues? → [Issues](../../issues)
