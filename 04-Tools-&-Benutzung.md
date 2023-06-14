## Benutzung des Readers
### Einrichten der Umgebung
#### Notwendige Software
Um das LockFrame und den Reader zu kompilieren, wird C++17 vorausgesetzt.

Um CMakeLists korrekt verwenden zu können, wird mindestens CMake 3.14 vorausgesetzt.

#### Kompilieren des Readers
Nach dem Klonen des Repositories und dem Navigieren in das `/reader`-Verzeichnis wird standardmäßige Kompilierung wie folgt ausgeführt:

```sh
cmake -DCMAKE_BUILD_TYPE=Release . && cmake --build .
```

Bitte beachten Sie, dass dies keine Statistiken erheben wird. Wenn Sie Statistiken erheben müssen, muss zur Kompilierzeit `DCOLLECT_STATISTICS` gesetzt sein:

```sh
cmake -DCMAKE_BUILD_TYPE=Release -DCOLLECT_STATISTICS=true . && cmake --build .
```

Des weiteren bietet der PWRUNDEAD-Detektor eine Kompilierzeit-Variable an, um ein Größenlimit der Vector-Clocks für jede einzelne Abhängigkeit zu setzen. Dieses ist standardmäßig auf 5 gesetzt. Möchten Sie dieses ändern, benutzen Sie `DPWRUNDEADDETECTOR_VC_PER_DEP_LIMIT`:

```sh
cmake -DCMAKE_BUILD_TYPE=Release -DPWRUND  
EADDETECTOR_VC_PER_DEP_LIMIT=5 -DCOLLECT_STATISTICS=true . && cmake --build .
```

### Benutzung
**Hinweis:** Sämtliche Beispiele werden UNIX-artige Pfade verwenden. Sollten Sie den Reader auf Windows verwenden, beachten Sie bitte, dass Pfade mit `\` anstelle von `/` angegeben werden müssen.

```sh
./reader -d [DETEKTOR] [--Flaggen] zu_analysierende_Tracedatei
```

#### Detektorauswahl
Detektoren werden mittels der Option -d, gefolgt von dem Namen des Detektors, ausgewählt.
Es ist möglich, mehrere Detektoren anzugeben. Die Detektoren werden in der Auftrittsreihenfolge sequentiell ausgeführt.

Da die Detektoren unterschiedliche interne Repräsentationen der Events haben, wird hierfür die Trace-Datei für jeden Detektor vollständig ausgelesen.

Das folgende Beispiel würde die Datei trace.txt im selben Verzeichnis mit den Detektoren PWR und PWRUNDEAD analysieren.

Alle aktuell implementierten Detektoren sind auf der [Liste von Detektoren](#liste-von-detektoren) zu finden. Um weitere Detektoren einzuführen, beachten Sie bitte die Informationen in [Neue Detektoren implementieren](#neue-detektoren-implementieren).

```sh
./reader -d PWR -d PWRUNDEAD trace.txt
```

#### Flaggen
Der Reader implementiert die folgenden Optionen, um die Ausführung zu beeinflussen.

- **-d** / **--detector**:  gibt einen Detektor an, der für die Analyse verwendet werden soll. Diese Option kann mehrfach gesetzt werden, um mehrere Detektoren auszuführen.
- **-o** / **--output**: definiert ein Verzeichnis, in welches die Ergebnisse geschrieben werden sollen. Die Ergebnisse werden standardmäßig in Dateien des folgenden Formats geschrieben: `DetectorName_Tracefile.txt` , so z.B. `PWR_trace.std.txt`.
  _Ist die Statistikerhebung aktiv,_ werden weitere Dateien mit dem Namen `DetectorName_STATS_Tracefile.txt` angelegt.
- **--no-console**: Standardmäßig gibt der Reader sämtliche Ergebnisse auf `stdout` heraus. Bei größeren Traces kann dies die Konsole fluten. Ist diese Option gesetzt, wird kein Ergebnis auf `stdout` herausgegeben. _Hinweis:_ Wenn diese Option gesetzt ist, ohne ein Ausgabe-Verzeichnis anzugeben, wird der Reader die Ausführung verweigern, da Sie sonst keine Möglichkeit hätten, die Ergebnisse einzusehen.
- **--speedygo**: Diese Option sollte mitgegeben werden, wenn die vorliegende Trace-Datei dem Speedygo-Format folgt.
- **--std**: Diese Option sollte mitgegeben werden, wenn die vorliegende Trace-Datei dem std-Format folgt.
- **-v** / **--verbose**: schreibt weitere Informationen zur Ausführzeit auf `stdout`, die für spätere Analyse nicht unbedingt relevant sind. Dies kann zu stark verlängerten Ausgaben auf `stdout` führen.
- **--csv**: verändert die standardmäßige "menschenlesbare" Ausgabe in eine komma-getrennte Ausgabe. _Hinweis: Dies verändert auch die Dateiausgabe, indem sich die Dateierweiterung der ausgegebenen Dateien von .txt auf .csv ändert._
- **--timestamp**: Funktioniert nur im Zusammenhang mit -o / --output. Ist diese Option gesetzt, werden die Dateien mit der aktuellen Zeit versehen, in dem folgenden Format: `DetectorName_Tracefile_year-month-day_hour-minute-second.txt`
  Beispiel:
  `PWR_trace.std_2023-04-22_13-24-16.txt`

#### Liste von Detektoren

| Detektor | Implementierung |
| --- | --- |
| PWR | PWR-Algorithmus https://github.com/sulzmann/source/blob/main/mplr2020-tr.pdf |
| PWROptimized4 | Optimiertes PWR, u.a. durch Nutzung von NoSync |
| UNDEAD | UNDEAD-Algorithmus https://people.umass.edu/tongping/pubs/undead-ase17.pdf |
| PWRUNDEAD | PWR + Undead nach Sulzmann & Stadtmüller https://dl.acm.org/doi/10.1145/3426182.3426185 |
| PWRUNDEADGuard | Wie PWRUndead, mit Guard-Locks |
| PWRPaper | PWR, optimiert durch Pointer und Verbesserungen nach Sulzmann |
| PWRSharedPointer | PWR mit geteilten Pointern |
| PWRNoSyncs | Wie PWRPaper mit Read, Write, Fork-Events ohne Synchronisationsschritt |
| PWRRemoveAfterSync | Wie PWRPaper, entfernt irrelevante Einträge während der Analyse |
| PWRRemoveSyncEqual | Wie PWRRemoveAfterSync, entfernt Einträge, sofern $V'[j] <= V[j]$ |
| PWRDontAddReads | Wie PWRPaper, alle Read-Events werden in der History ignoriert. |


### Statistikerhebung
**Bitte beachten Sie:** Wegen der möglichen, stark variablen Laufzeitverlängerung je nach Detektorimplementierung durch das Erheben von Statistiken ist diese beim standardmäßigen Kompilieren abgeschaltet.
Um Statistikerhebung in Detektoren und im Reader selbst zu aktivieren, muss dieser mit `-DCOLLECT_STATISTICS` kompiliert werden.

Statistiken werden, genau wie gefundene Konflikte, auf `stdout` ausgegeben. (außer wenn --no-console gesetzt wurde.)
Wenn Sie eigene Detektoren implementieren möchten, beachten Sie bitte auch den Abschnitt [Statistiken zur Laufzeit erheben](#statistiken-zur-laufzeit-erheben).

Manche implementierte Detektoren im Repository erheben einzelne Statistiken. Diese werden ebenso in `stdout` herausgegeben. Sollte ein Ausgabeverzeichnis (siehe [Flaggen](#flaggen)) aktiviert sein, werden weitere Dateien erzeugt, um die vom Detektor erhobenen Statistiken festzuhalten.

## Neue Detektoren implementieren
Um einen neuen Detektor für LockFrame zu erstellen, müssen Sie das `Detector`-Interface (siehe `detector.hpp`) vollständig implementieren. 

```c++
class MyDetector: public Detector {
	// Implementierung Ihres Detektors.
}
```
Dies ermöglicht es, den Detector für LockFrame verfügbar zu machen. 

Wenn Sie Ihren Detektor im existierenden Reader verwenden wollen, lesen Sie bitte bei [Detektor im Reader verfügbar machen](#detektor-im-reader-verfügbar-machen) weiter. 

Wenn Sie das LockFrame alleinstehend verwenden wollen, geht es stattdessen bei [#Detektor einer Lockframe-Instanz zuweisen / Manuelle Ausführung](#detektor-einer-lockframe-instanz-zuweisen--manuelle-ausf%C3%BChrung) weiter.

### Detektor im Reader verfügbar machen
Die Datei `reader.cpp` enthält eine `std::unordered_map<std::string, Detector *> detectors`.  Damit ein implementierter Detektor von dem Reader ausgeführt werden kann, sollte dieser mit einem identifizierenden String ohne Leerzeichen benannt werden, und instanziert werden:

```c++
// reader.cpp, L25
std::unordered_map<std::string, Detector *> detectors = {
	{"PWR", new PWRDetector()},
	// ... other detectors here...
	{"CustomDetector", new CustomDetectorImplementation()}
};
```

### Event-API
Eventmeldungen (read, write, ...) werden von dem Reader-Programm während der Auslese-Phase mit den folgenden Parametern aufgerufen:


- `ThreadID (int)` - eine eindeutige numerische ID des aufrufenden Threads.
- `TracePosition (int)` - die Zeile im Trace, wo dieses Event auftritt.
- `ResourceName (int)` - numerische Repräsentation der Ressource, auf welche zugegriffen wird.


Jeder Detektor sollte die Events implementieren, welche für seine Analyse relevant sind.
Die Event-Handler sind entsprechend ihrer Semantik zu benutzen. So wird `read_event` aufgerufen, wenn im Trace ein Lesezugriff gefunden wurde.

Die folgenden Event-Melder werden vom Reader für die entsprechenden Trace-Elemente aufgerufen:

- `read_event(ThreadID, TracePosition, ResourceName)` 
- `write_event(ThreadID, TracePosition, ResourceName)`
- `acquire_event(ThreadID, TracePosition, ResourceName)`
- `release_event(ThreadID, TracePosition, ResourceName)`
- `fork_event(ThreadID, TracePosition, ResourceName)`
- `join_event(ThreadID, TracePosition, ResourceName)`
- `notify_event(ThreadID, TracePosition, ResourceName)`
- `wait_event(ThreadID, TracePosition, ResourceName)`

### Erkennung von Data Races
#### Meldung von Data Races
Data Races werden durch LockFrame als ein `DataRace` repräsentiert, welche folgende Struktur haben:

```c++
typedef struct
{
	ResourceName resource_name;  
	TracePosition trace_position;  
	ThreadID thread_id_1;  
	ThreadID thread_id_2;
} DataRace;
```
Die Datentypen sind äquivalent zu denen aus dem Reiter [Event-Meldungen](#2-event-meldungen), und werden intern als `int` repräsentiert. Dabei bilden thread_id_1 und thread_id_2 die Threads, die in Konflikt getreten sind, ab.

Um ein Data Race / eine Erkennung zu melden, wird `report_race` verwendet.
`void report_race(DataRace race)` nimmt hierbei das fertige struct-kompatible Objekt entgegen.

#### Berechnung von Data Races
`get_races()` wird einmalig nach dem vollständigen Auslesen der Trace-Datei ausgeführt. Diese ruft die gleich benannte Funktion `get_races()` der Detektorimplementierung auf, welche eventuell weitere notwendige Analyse auf den ausgelesenen Trace-Daten durchführt. 

Am Ende der Analyse werden alle mit `report_race` gemeldeten Konflikte als `std::vector<DataRace>` herausgegeben.
Von dem direkten Auslesen oder Beschreiben von `LockFrame->races` wird abgeraten.

### Detektor einer Lockframe-Instanz zuweisen / Manuelle Ausführung
**Bitte beachten Sie:** Dieser Schritt ist nur relevant, wenn Sie Ihren Detektor außerhalb von dem normalen Aufruf im Reader ausführen möchten. Die normale Ausführung des Readers übernimmt diesen Schritt, sofern Sie diesen wie in [Detektor im Reader verfügbar machen](#detektor-im-reader-verfügbar-machen) beschrieben hinzugefügt haben.

Um eine Lockframe-Instanz funktionstüchtig zu machen, muss diese einen instanzierten Detektor zugewiesen bekommen.
Dies geschieht mittels `set_detector(*detector)`.

Nach der Instanzierung sind alle Funktionen des Detektors über die zuvor angegebenen Funktionen erreichbar.

```c++
// Erstellung eines neuen Lockframes, und das Speichern der Addresse
LockFrame* lockframe = new LockFrame();

// Detektor erstellen und dem Lockframe zuweisen
PWRDetector* pwrDetector = new PWRDetector();
lockFrame->set_detector(pwrDetector);

// Zugriff auf Events nun möglich
lockFrame->write_event(1, 1, 1);
lockFrame->acquire_event(1, 2, 2);
std::vector<DataRace> races = lockFrame->get_races();
```

### Statistiken zur Laufzeit erheben
**Bitte beachten Sie:** Das Erheben von Statistiken kann die Laufzeit des Detektors negativ beeinflussen. Um diese Beeinflussung zu vermeiden, muss der Reader mit `-DCOLLECT_STATISTICS=true` kompiliert werden, um die Erhebung von Statistiken zu aktivieren.
Entsprechend sollten Ihre Operationen, die nur für Statistik relevant sind, sich innerhalb eines `#ifdef COLLECT_STATISTICS` - Block befinden.

```c++
#ifdef COLLECT_STATISTICS
resource_intensive_collection();
#endif // COLLECT_STATISTICS
```

Um Statistiken zu erheben, wird `report_statistic()` vom LockFrame angeboten. Statistiken werden grundsätzlich als ein Schlüssel-Wert-Paar angegeben, wobei der Schlüssel grundsätzlich durch ein `std::string` repräsentiert wird, und der Wert entweder als `std::string` oder hierzu konvertierbares Objekt repräsentiert wird.

Die aktuelle Implementierung besitzt Overloads für Objekte des Typs `size_t`, und `std::vector<size_t>`. Sämtliche Werte sollten jedoch zum Zeitpunkt des Meldens string-kompatibel sein.

`report_statistic(StatisticReport report)`

`report_statistic(std::string key, std::string value)`

