## Erklärung
Parkt den Roboter in der ersten leeren Parklücke.
Das Parkschild wird von der sign_recognition erkannt, dann wird per Kamera und Canny/HoughLines nach der ersten Begrenzungslinie der Parklücken gesucht. Wurde diese gefunden, fährt der Roboter eine fest programmierte Zeit vorwärts und schaut dann per Laserscanner, ob zu seiner rechten Seite genug Platz ist. Dabei werden genau 3 Parklücken beobachtet.

## Parameter
- deadreconing_time: Fahrzeit zwischen Parklücken
- canny_high, canny_low: Parameter für Canny-Algorithmus
- threshold, min_line_length, max_line_gap: Parameter für Hough-Lines-Algorithmus

## Publisher
- parking_in_progress: Booleanwert, ob der Roboter parkbereit ist
- parking_cmd: Fahrbefehle zum einparken
