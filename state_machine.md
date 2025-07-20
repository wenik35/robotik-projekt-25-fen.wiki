## Erklärung
Master-Node, die die Daten aller anderen Nodes verwaltet und Fahrbefehle an den Roboter weiterleitet

## Parameter
- force_stop: Verhindert, dass der Roboter fährt

## Publisher
- status: Gibt State-Updates als String aus
- cmd_vel: Fahrbefehle für den Roboter
- overwright: Boolean der Befehlnodes unterbricht und zurücksetzt