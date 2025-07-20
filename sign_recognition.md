## Erklärung
Nutzt die Kamera, um Schilder zu erkennen. Die Position von Schildern wird im festgelegten Bereich anhand des Blautons (in HSV) erkannt. Die Ermittlung der Art des Schildes erfolgt mittels template matching. Wenn die Konfidenz der Klassifizierung hoch genug ist, wird sie akzeptiert. Gepublished wird nur bei Änderung des erkannten Schilds.

## Parameter
- lower_bound: Untergrenze Blauton in HSV
- upper_bound: Obergrenze Blauton in HSV
- scalar: Skalierungsfaktor, mit dem das Bild verkleinert wird, um Artefakte zu entfernen
- crop_l, crop_r, crop_b, crop_t: Grenzen des tatsächlichen verwendeten Bildes

## Publisher
- sign_seen: Gibt erkanntest Schild als Integerwert zurück
  - -1: kein Schild erkannt
  - 0: Parkplatz
  - 1: Geradeaus fahren
  - 2: Links abbiegen
  - 3: Rechts abbiegen