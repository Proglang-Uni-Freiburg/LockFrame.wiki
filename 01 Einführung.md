Programmcodes und die damit verbundenen Anwendungen sind nicht immer inhärent sequentiell. Moderne Programme verwenden sogenanntes Multithreading, um einzelne Aufgaben parallel zu anderen Aufgaben ausführen zu können.
Dadurch, dass im Multithreading mehrere Prozesse gleichzeitig laufen, kann es allerdings zu konkurrierenden Aufrufen auf die gleiche Ressource kommen. Sind diese Aufrufe in ihrer Reihenfolge nicht festgelegt, kann sich ein Data Race bilden - das Programm gibt nun einen anscheinend nicht-deterministischen Ausgabewert heraus.

Das Erkennen von solchen Data Races kann insbesondere bei großen Programmen schnell sehr zeitaufwändig werden und damit für manuelle Analyse nicht mehr sinnvoll oder gar unmöglich sein. 
Entsprechend wird für die Analyse von diesen Programmen mithilfe von Algorithmen gearbeitet, die diese Data Races erkennen können.

Jan Metzger hat in seiner Bachelorarbeit hierfür die Schnittstelle LockFrame entwickelt, welche diese Algorithmen standardisiert ausführen kann. Hierzu wurde zusätzlich ein Programm entworfen, welches Trace-Dateien ausliest und mit dem LockFrame auswertet. Im Rahmen dieses Bachelorprojekts wurde dieses Programm erweitert und LockFrame selbst dokumentiert, um weitere Detektoren einfacher entwickeln zu können und deren Benutzung einfacher zu gestalten.

