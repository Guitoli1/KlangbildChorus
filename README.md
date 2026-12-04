# Klangbild Chorus

Eimerketten-Chorus, Ensemble, Vibrato und Flanger in einem Gerät – vom warmen 80er-Chorus bis zum
langsamen Jet-Flanger. Audio Unit für Logic Pro (außerdem VST3 und Standalone), gebaut mit [JUCE](https://juce.com).
Gehört vor oder hinter das Amp-Profil (NAM) – vor dem Amp klingt es wie ein Bodentreter, dahinter breiter und sauberer.

![Klangbild Chorus](docs/screenshot.png)

## Bedienung

| Regler | Wirkung |
|---|---|
| **Geschwindigkeit** | 0,05 – 10 Hz, oder im Songtempo (TEMPO: IM TAKT + Notenwert von 2 Takten bis 1/16) |
| **Tiefe** | wie weit die Verzögerung schwingt |
| **Modus** | *Chorus* (Dreieck-LFO, 4–20 ms) · *Ensemble* (drei Abgriffe, 120° versetzt – sehr breit) · *Vibrato* (nur das verzögerte Signal, Tonhöhe schwankt) · *Flanger* (0,25–6 ms, exponentieller Sweep) |
| **Mitte** | Grundverzögerung: kurz ↔ lang |
| **Rückkopplung** | ±95 % – beim Flanger voll wirksam (positiv: hohl/singend, negativ: metallisch), beim Chorus halb |
| **Mix** | trocken ↔ nass, gleiche Lautheit (beim Vibrato immer 100 % nass) |
| **Stereo-Bild** | rechter Kanal mit um 90° versetztem LFO |
| **Charakter** | *Eimerkette*: begrenzte Bandbreite (6,5 kHz Chorus, 9 kHz Flanger) und weiche Sättigung wie ein BBD-Chip · *Klar*: volle Bandbreite |

Das Fenster zeigt den Eimerketten-Chip: Die Zahl der genutzten „Eimer“ folgt der Verzögerung, der Füllstand dem Signal.

### Presets
Standard · Chorus – 80er breit · Chorus – dezent & warm · Chorus – Clean-Funk · Ensemble – Streicher-Breite ·
Vibrato – leiernd · Flanger – Jet langsam · Flanger – metallisch · Flanger – Funk-Sweep · Bass-Chorus ·
Im Takt – Flanger über 1 Takt

Eigene Einstellungen über die Leiste **Meine Presets** oben im Fenster.

### Messwerte (48 kHz)
- Pegel aller Presets gegenüber trocken: −1,3 … +0,4 dB
- Stereo-Presets: Korrelation L/R +0,3 … +0,8 (breit, aber monotauglich)
- Vibrato 5 Hz, Tiefe 30 %: ±45 Cent
- Flanger mit ±95 % Rückkopplung stabil
- Keine Latenz

## Installation in Logic Pro

Am einfachsten über den [Klangbild-Installer](https://github.com/Guitoli1/KlangbildInstaller):

```bash
curl -fsSL https://raw.githubusercontent.com/Guitoli1/KlangbildInstaller/main/install.sh | bash
```

## Selbst bauen

```bash
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
```
