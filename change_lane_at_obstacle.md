## Erklärung
Nutzt den Laserscanner, um Hindernisse direkt vor dem Roboter zu erkennen.
Wenn ein Hindernis erkannt wird, wechselt der Roboter die Fahrbahn und fährt weiter. Dabei wird der letzte Befehl der follow_lane-Node noch einmal ausgeführt, um besonders in Kurven ein verlieren der Fahrbahn zu vermeiden.
Sobald in einem Bereich von 250° bis 350° (recht von Roboter) kein Hindernis mehr erkannt wird, wechselt der Roboter zurück auf die richtige Fahrbahnseite.

## Parameter
- detection_distance: Distanz, ab der ein Hindernis erkannt werden soll

## Publisher
- lane_change_in_process: Gibt einen entsprechenden Boolean aus, wenn ein Hindernis auftaucht und die Spur gewechselt wird
- change_lane: Fahrbefehle zum Spurwechsel