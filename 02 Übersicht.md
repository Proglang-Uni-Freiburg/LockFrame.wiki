**LockFrame** ist eine standardisierte Schnittstelle bzw. ein Interface, welches in C++ 17 geschrieben wurde. Diese Schnittstelle ermöglicht vergleichbare Implementierung von mehreren Data-Race-Detektoralgorithmen.
Im Rahmen der Bachelorarbeit von Jan Metzger wurde LockFrame unter anderem dafür verwendet, die Kombination der Algorithmen PWR und Undead mit dem alleinstehenden PWR zu vergleichen.

**Reader** bezeichnet im folgenden eine Implementierung des LockFrames in C++, welches die LockFrame-Schnittstelle für die eigentliche Funktionalität benutzt.
Der Reader ist eine exemplarische Automatisierungsmöglichkeit für das LockFrame und erlaubt es, mehrere Race-Detektoren über Trace-Dateien standardisiert auszuführen und miteinander zu vergleichen.
Im Rahmen des Bachelorprojektes wurde vor allem dieser Reader erweitert, um die weiterführende Automatisierung und Analyse der erhobenen Daten einfacher zu gestalten.


