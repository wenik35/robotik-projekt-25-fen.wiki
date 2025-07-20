## Erklärung
Nutzt die Kamera, um Schilder zu erkennen.

### Publisher
- sign_seen: Gibt erkanntest Schild als Integerwert zurück
  - 0: Parkplatz
  - 1: Geradeaus fahren
  - 2: Links abbiegen
  - 3: Rechts abbiegen

### Parameter
- lower_bound: Untergrenze Blauton in HSV
- upper_bound: Obergrenze Blauton in HSV
- scalar: Skalierungsfaktor, mit dem das Bild verkleinert wird, um Artefakte zu entfernen
- crop_l, crop_r, crop_b, crop_t: Grenzen des tatsächlichen verwendeten Bildes