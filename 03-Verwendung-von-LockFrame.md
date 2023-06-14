# Allgemeine Verwendung
## Existierende Detektoren
Im Rahmen der Bachelorarbeit von Jan Metzger wurden bereits mehrere Detektoren implementiert, um diese effektiv vergleichen zu können. Eine vollständige Auflistung dieser Detektoren finden Sie hier: [04 Tools & Benutzung#Liste von Detektoren](https://github.com/Proglang-Uni-Freiburg/LockFrame/wiki/04-Tools-&-Benutzung#liste-von-detektoren).

Um einen oder mehrere Detektoren mittels dem Reader auszuführen, sollten deren Namen als Argumente vor der zu analysierenden Trace-Datei angegeben werden. So wird das folgende Beispiel die Detektoren PWR und PWRUndead auf traceFile.txt ausführen:

```sh
./reader -d PWR -d PWRUndead ./path/to/trace/traceFile.txt
```

Für weitere Argumente und Informationen über den Reader beachten Sie bitte den Abschnitt [04 Tools & Benutzung#Benutzung des Readers](https://github.com/Proglang-Uni-Freiburg/LockFrame/wiki/04-Tools-&-Benutzung#benutzung-des-readers).

## Neue Detektoren implementieren
Um weitere Detektoren in LockFrame zu implementieren, müssen Sie das Detector-Interface (siehe `detector.hpp`) vollständig implementieren. 
_Beachten Sie hierbei bitte sämtliche Informationen in [04 Tools & Benutzung#Neue Detektoren implementieren](https://github.com/Proglang-Uni-Freiburg/LockFrame/wiki/04-Tools-&-Benutzung#neue-detektoren-implementieren)._




# Typische Workflows
Für eine vollständige exemplarische Automatisierung des LockFrames werden wir uns in diesem Rahmen auf die modifizierten Python-Skripte von Jan Metzger beziehen.
Diese Skripte automatisieren und abstrahieren die Benutzung des Readers, und übernehmen mehrere Schritte, um diese wiederholt identisch auszuführen.

## Analyse einer Trace-Datei mit einem Detektor
Der folgende Workflow bezieht sich auf die Python-Datei `example_runPwrUndead.py`. 
In dieser Erklärung gehen wir davon aus, dass die folgenden Variablen passend zur Dateistruktur gesetzt sind:

- `READER_PATH` als der direkte Pfad zum Reader selbst.
- `READER_OUT_PATH` als der Pfad, in welchem die Ergebnisse gespeichert werden.
- `TRACE_FILE_PATH` als der Pfad für die zu analysierende Trace-Datei.

Um eine standardisierte Ausführung zu ermöglichen, wird der Reader von dem Skript zunächst mit den entsprechenden Argumenten kompiliert. In diesem Skript wird der Reader mit aktivierter Statistikerhebung und dem Standardwert 5 für die PWRUNDEAD-Vectorclockgröße kompiliert.
Weitere Informationen zu dem offiziellen subprocess-Modul finden Sie hier: https://docs.python.org/3.10/library/subprocess.html#module-subprocess

```Python
def build():  
    print("Building reader...")  
    result = subprocess.run(['cmake', '-DCMAKE_BUILD_TYPE=Release', '-DCOLLECT_STATISTICS=1',  
                             '-DPWRUNDEADDETECTOR_VC_PER_DEP_LIMIT=5', '.'],  
                            cwd=READER_PATH)  
    if result.returncode != 0:  
        raise Exception('Compile step failed')  
    result = subprocess.run(['cmake', '--build', '.'], cwd=READER_PATH)  
    if result.returncode != 0:  
        raise Exception('Build step failed')  
    print("Build finished.")
```

Um die Analyse nun durchzuführen, wird der Reader mit den zuvor gesetzten Detektoren und der zuvor gesetzten Trace-Datei ausgeführt.

```Python
def run_analysis():  
    print("Commencing analysis...")
    # Das Ausgabe-Verzeichnis wird erzeugt, sollte es noch nicht existieren.  
    if not os.path.exists(READER_OUT_PATH):  
        os.makedirs(READER_OUT_PATH)
	# Definieren der Kommandozeilen-Argumente.  
    args = ['./reader', '-o', READER_OUT_PATH, '--no-console', '-v', "--std", "-d PWRUNDEAD", TRACE_FILE_PATH]
    # Ausführen des Readers.  
    process = subprocess.run(args, universal_newlines=True, text=True, cwd=READER_PATH)
    # Überprüfen auf fehlerhaften Zustand.  
    if process.returncode != 0:  
        raise subprocess.CalledProcessError(process.returncode, args)  
    print("Analysis has concluded.")
```

Analog zu anderen typischen Python-Scripts wird zuletzt die main-Funktion definiert, und bei direktem Aufruf der Datei ausgeführt.

```Python
def main():  
    build()  
    run_analysis()  
  
  
if __name__ == "__main__":  
    main()
```

## Standardisierte Analyse von mehreren Trace-Dateien
Der folgende Workflow bezieht sich auf die Datei `example_runMultipleTraces.py`.
In diesem Beispiel sollen exemplarisch mehrere Trace-Dateien innerhalb eines Verzeichnisses mit mehreren Detektoren analysiert werden.

Zunächst wird das Skript um eine Funktion erweitert, die sämtliche Dateien im angegebenen Trace-Verzeichnis findet:

```Python
def find_all_trace_files():  
    if not TRACE_FILE_PATH.is_dir():  
        print("The supplied path is not a directory. Exiting.")  
        sys.exit(1)  
    trace_files = []  
    for file in os.listdir(TRACE_FILE_PATH):  
        if file.endswith(".std"):  
            absolutePath = TRACE_FILE_PATH.joinpath(str(file)).resolve()  
            trace_files.append(absolutePath)  
    if len(trace_files) == 0:  
        print("No trace files could be found in the supplied path. Exiting.")  
        sys.exit(1)  
    return trace_files
```

Die existierende `run_analysis()` - Funktion lässt sich nun um einen Iterator über diese Tracefiles erweitern.

```Python
def run_analysis():  
    print("Commencing analysis...")  
    traceFiles = find_all_trace_files()  
  
    if not os.path.exists(READER_OUT_PATH):  
        os.makedirs(READER_OUT_PATH)  
  
    for filePath in traceFiles:  
        args = ['./reader', '-o', READER_OUT_PATH, '--no-console', '-v', "--std", "-d PWRUNDEAD", filePath]  
        process = subprocess.run(args, universal_newlines=True, text=True, cwd=READER_PATH)  
        if process.returncode != 0:  
            raise subprocess.CalledProcessError(process.returncode, args)  
  
    print("Analysis has concluded.")
```

Dadurch, dass der Reader mehrere Detektoren als Argument entgegen nehmen kann, ist es trivial, weitere Detektoren in die automatische Analyse aufzunehmen:

```Python
        args = ['./reader', '-o', READER_OUT_PATH, '--no-console', '-v', "--std", "-d PWRUNDEAD", "-d PWR", "-w- PWRPaper", filePath] 
```

## Analyse und Plotting von Event-Typen in einem Trace
Der folgende Workflow bezieht sich auf die Datei `example_createEventTypeGraph.py`.

Dieses Beispiel soll lediglich eine mögliche Herangehensweise an die weitere Verarbeitung von den herausgegebenen Dateien darstellen.
Hierzu ziehen wir den Detektor PWROptimized4 heran, um die gemeldeten Trace-Vorkommnisse zu nutzen.

Der Detektor und das Ausgabeformat werden entsprechend erneut verändert, indem wir das CSV-Ausgabeformat benutzen und den Detektor ändern (vgl. [Standardisierte Analyse von mehreren Trace-Dateien](#standardisierte-analyse-von-mehreren-trace-dateien)):

```Python
args = ['./reader', '-o', READER_OUT_PATH, '--no-console', '-v', "--std", "--csv", "-d PWROptimized4", filePath]
```

Außerdem wird eine weitere Funktion eingeführt, die die Dateien ausliest und verarbeitet.
Zunächst werden alle relevanten Statistikdateien mittels `glob` im Ausgabeverzeichnis identifiziert, und Zeile für Zeile ausgelesen.
Diese Ergebnisse werden als Dictionary gespeichert.

```Python
def collect_and_plot_results():

    statResultsList = glob.glob(str(READER_OUT_PATH) + "/PWROptimized4_STATS_*")  
    originalStats = {}  
    eventKeys = ["reads", "writes", "acquires", "releases", "forks", "joins", "notify", "notifywait"]  
    matplotData = {key: [] for key in eventKeys}  
  
    for foundFilepath in statResultsList:  
        traceName = os.path.basename(foundFilepath).split("_")[-1].replace(".std.csv", "")  
        originalStats[traceName] = {}  
        with open(foundFilepath) as statsFile:  
            for line in statsFile:  
                stat = line.split(",")  
                originalStats[traceName][stat[0]] = stat[1].strip()
```

Da die Statistikerhebung auch weitere Statistiken zu Rate zieht, wird dieses Dictionary auf die relevanten Schlüssel gefiltert.
Die gefilterten Schlüssel können nun als ein prozentualer Anteil interpretiert werden, und werden im finalen Daten-Objekt gespeichert.

```Python
def collect_and_plot_results():
	# ... Fortsetzung des vorherigen Codes.
	for traceName in originalStats.keys():  
    traceStats = originalStats[traceName]    
    filteredStats = {key: int(traceStats[key]) for key in eventKeys}  
    # Prozentuale Berechnung.  
    totalEvents = sum(filteredStats.values())  
    for key, value in filteredStats.items():  
        matplotData[key].append(value / totalEvents * 100)	
```

Die resultierenden Daten können schlussendlich mittels der Matplot/Panda-Bibliothek als Grafik ausgegeben werden.

```Python
def collect_and_plot_results():
	# ... Fortsetzung des vorherigen Codes.
	df = pandas.DataFrame(matplotData, index=originalStats.keys())  
	ax = df.plot.barh(stacked=True, rot=0)  
	ax.legend(loc='upper center', bbox_to_anchor=(  
	    0.5, 1.2), ncol=4, fancybox=True)  
	ax.set_ylabel("[%]", loc="top", rotation="horizontal")  
	ax.yaxis.set_label_coords(1, -0.065)  
	plt.margins(y=0.1)  
	plt.subplots_adjust(top=0.82, left=0.2)  
	plt.savefig(pathlib.Path(__file__).parent.joinpath('eventtypes.png'), bbox_inches='tight')  
	plt.close()
```
![Exemplarische Ausgabe des Python-Skripts.](https://github.com/Proglang-Uni-Freiburg/LockFrame/wiki/img/eventtypes.png)

Ähnliche Analyse kann über sämtliche erhobenen Statistiken und erkannten Data-Races über ähnliche Methodik erfolgen.