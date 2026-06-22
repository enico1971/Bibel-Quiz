<p align="center">
  <img src="assets/banner.png" alt="Tesori di Conoscenza" width="100%">
</p>

<p align="center">
  <em>Biblisches Wissensspiel mit zwei Spielmodi in vier Sprachen.</em><br>
  <em>A Bible-themed knowledge game with two modes in four languages.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Modi-Rad%20%2B%20Quiz-f0c040">
  <img src="https://img.shields.io/badge/Sprachen-IT%20·%20DE%20·%20EN%20·%20ES-00e5ff">
  <img src="https://img.shields.io/badge/Fragen-226%20pro%20Sprache-f0c040">
  <img src="https://img.shields.io/badge/Abhängigkeiten-keine-22c55e">
  <img src="https://img.shields.io/badge/Plattform-Browser-1e3a55">
</p>

---

## 🇩🇪 Über das Spiel

**Tesori di Conoscenza** (Schätze der Erkenntnis) ist ein Wissensspiel rund um biblische
Themen. Es läuft komplett im Browser – ohne Installation, ohne Server, ohne Internet.
Eine einzige HTML-Datei enthält alles: Spiel, Fragen, Bilder und Musik.

### Zwei Spielmodi

| Modus | Beschreibung |
|-------|--------------|
| 🎯 **Rad der Erkenntnis** | Drehe das Rad und errate Wort für Wort den gesuchten Begriff – im Stil von „Glücksrad / Wheel of Fortune". |
| ❓ **Quiz** | Eine Frage, drei Antworten (A · B · C). Wähle die richtige und sammle Punkte – mit Zeitbonus, je schneller du antwortest. |

Beide Modi nutzen **dieselben Kategorien und Fragen**.

### Eigenschaften

- 🌍 **4 Sprachen:** Italienisch, Deutsch, Englisch, Spanisch – beim Start automatisch nach Gerätesprache
- 📊 **3 Schwierigkeitsgrade:** leicht, mittel, schwer
- 📚 **226 Fragen pro Sprache** in vielen thematischen Kategorien (Gott, Personen, Orte, Tiere, Pflanzen, Zahlen, Frucht des Geistes, Prophezeiung u. v. m.)
- 👥 **1–3 Spieler** mit Punktezählung und Rundenwechsel
- 🧠 **Durchdachtes Quiz:** falsche Antworten passen zur Kategorie und zum Antworttyp; Gottes Name erscheint nie als bloße falsche Auswahl
- 🎵 **Kurzer Refrain** beim Musik-Feld (eingebettet, offline)
- 📱 **Mobil-optimiert** + eigenes Icon für „Zum Home-Bildschirm hinzufügen" (iPhone)
- 🚫 **Keine Abhängigkeiten**, läuft vollständig offline

---

## ▶️ Spielen

### Lokal
Lade das Repository herunter und öffne `index.html` per Doppelklick im Browser. Fertig.

### Online (GitHub Pages)
1. Repository auf GitHub hochladen.
2. **Settings → Pages → Branch:** `main`, Ordner `/ (root)` → **Save**.
3. Nach kurzer Zeit ist das Spiel unter
   `https://<dein-benutzername>.github.io/<repo-name>/` erreichbar.

> Tipp: Lege unter **Settings → General → Social preview** das Bild
> `assets/social-preview.png` fest, damit geteilte Links schön aussehen.

---

## 🎮 Spielablauf

1. **Startseite** → auf „Play" tippen (Sprache ist bereits nach Gerät vorgewählt, lässt sich aber umstellen)
2. **Modus** wählen – Rad der Erkenntnis oder Quiz
3. **Spielerzahl** wählen (1–3)
4. **Schwierigkeit** wählen
5. **Kategorie** wählen – und los geht's!

---

## 🗂️ Projektstruktur

```
.
├── index.html               # Das komplette Spiel (HTML + CSS + JS + Daten + Audio)
├── assets/
│   ├── icon.svg             # Bibel-Icon (skalierbar, Favicon)
│   ├── icon.png             # Icon 512×512
│   ├── icon-256.png         # Icon 256×256
│   ├── icon-512.png         # Icon 512×512
│   ├── favicon-64.png       # Favicon 64×64
│   ├── apple-touch-icon.png # Home-Screen-Icon (iPhone, 180×180)
│   ├── banner.png           # Banner für die README
│   └── social-preview.png   # Vorschaubild 1280×640 für GitHub
├── .gitignore
└── README.md
```

---

## ✏️ Eigene Fragen hinzufügen

Alle Inhalte stehen direkt in `index.html` im Objekt `i18n`. Pro Sprache (`it`, `de`, `en`, `es`)
gibt es einen Block `data` mit drei Schwierigkeitsstufen. Jede Kategorie hat einen `name`
und eine Liste von Paaren `{ h, s }`:

```js
{ name: "MEINE KATEGORIE", pairs: [
    { h: "Der Hinweis bzw. die Quizfrage", s: "LÖSUNG" },
    { h: "…", s: "…" }
]}
```

- `h` = Hinweis (im Rad) bzw. Frage (im Quiz)
- `s` = die Lösung / richtige Antwort (Großbuchstaben; nur Buchstaben aus dem Gitter der Sprache verwenden)

Im Quiz werden die zwei falschen Antworten automatisch aus derselben Kategorie und vom
gleichen Antworttyp gezogen – du musst nur die richtige Antwort pflegen.

### Eigenes Lied verlinken (optional)
Ganz oben im Skript gibt es `window._songLinks`. Dort kannst du offizielle Links (z. B. den
„Teilen"-Link eines Liedes von jw.org) eintragen; sie werden nur bei bestehender
Internetverbindung als antippbarer Link angezeigt. Es wird nichts kopiert, nur verlinkt.

---

## 🛠️ Technik

Reines **HTML, CSS und JavaScript** (Vanilla, keine Frameworks, keine Build-Tools, keine
externen Abhängigkeiten). Audio und Grafik sind als Daten eingebettet, daher läuft das Spiel
auch komplett offline.

---

## 🇬🇧 English summary

**Tesori di Conoscenza** ("Treasures of Knowledge") is a single-file, offline browser game on
Bible themes, available in Italian, German, English and Spanish (auto-selected by device
language). It offers two modes that share the same categories and questions: a **Wheel** mode
(guess the word, Wheel-of-Fortune style) and a **Quiz** mode (one question, three answers).
Three difficulty levels, 1–3 players, 226 questions per language. Quiz distractors match the
question's category and answer type, and God's name is never used as a mere wrong option. Just
open `index.html` – no setup required.

---

## 📄 Lizenz

Für dieses Projekt ist noch keine Lizenz festgelegt. Wähle eine, die zu deinen Wünschen passt
(z. B. **MIT** für maximale Offenheit oder **CC BY-NC** für nicht-kommerzielle Nutzung), und
lege sie als `LICENSE`-Datei ab.
