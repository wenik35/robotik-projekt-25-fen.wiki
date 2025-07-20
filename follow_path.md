## Erklärung
Diese Node ist für das Fahren auf der Fahrbahn zuständig.
Dafür wird die untere Hälfte des Bilds in eine Vogelperspektive gewarpt, dann werden mithilfe von Canny Edge Detection und der Hough-Transformation Linien im Bild erkannt. Unser Filteralgorithmus sucht dann in diesen Linien Paare, die annähernd parallel und nebeneinander verlaufen. Die so gefundenen Linien werden in rechte und linke Fahrbahnbegrenzungen sortiert, der Durchschnitt dieser Listen bildet die Fahrbahnbegrenzung. Der Roboter fährt mit einer konsistenten Geschwindigkeit vorwärts und berechnet seine Lenkbewegungen aus der Summe von Winkel und Offset der Begrenzungslinien.

## Parameter
- speed_drive: Geschwindigkeit, mit der der Roboter vorwärts fährt.
- canny_high, canny_low: Parameter für den Canny-Algorithmus
- threshold, min_line_length, max_line_gap: Parameter für den Hough-Lines-Algorithmus

## Publisher
- follow_path_cmd: Fahrbefehle zur Vorwärtsbewegung innerhalb der Fahrbahn