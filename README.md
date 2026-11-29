# CPU Scheduling Simulator

**Group-9-CPU-SCHEDULING-PT101**

A Python console application that simulates and compares classical CPU scheduling algorithms. Enter processes with arrival and burst times, view ASCII Gantt charts, inspect step-by-step Round Robin quantum traces, and compare turnaround, waiting, and response time metrics across algorithms.

> Modular Python. No external libraries. Python 3.10 or newer.

## Contents

<<<<<<< HEAD
- [Algorithms](#algorithms)
- [Features](#features)
- [How to Run](#how-to-run)
- [Menu](#menu)
- [Sample Run](#sample-run)
- [How It Works](#how-it-works)
- [Testing](#testing)
- [Project Structure](#project-structure)
- [Members](#members)
- [Academic Information](#academic-information)
- [Disclosure of Assistance and Tools](#disclosure-of-assistance-and-tools)
=======
* [**User Guide (`USER_GUIDE.md`)**](USER_GUIDE.md) — Setup requirements, interactive menu controls, input rules, and output interpretation.
* [**Testing Evidence (`TESTING.md`)**](TESTS.md) — Verified test cases (`TC1`–`TC8`) comparing expected vs. actual console outputs and input validation checks.
>>>>>>> c3201f5e3776bfa3f8bc80230ac21aa2f6f2cc89

## Algorithms

- **FCFS (First-Come, First-Served)** - Non-preemptive scheduling that executes processes strictly in order of arrival.
- **SJF (Shortest Job First)** - Non-preemptive scheduling that selects the arrived process with the smallest total Burst Time.
- **SRTF (Shortest Remaining Time First)** - Preemptive version of SJF that interrupts the running process whenever a newly arrived process has a shorter remaining burst time.
- **Round Robin (RR)** - Preemptive time-sliced scheduling that cycles through the ready queue using a user-defined Time Quantum.

## Features

- Interactive console menu with a **Compare All** side-by-side summary option
- Manual entry and live replacement (`Option 6`) of process workloads (`P1`–`P10`)
- Strict input validation (catches letters, decimals, negative Arrival Times, zero/negative Burst Times or Time Quantums, and invalid menu numbers)
- Automatic handling of CPU `IDLE` intervals when no process has arrived yet
- Dynamic **ASCII Gantt Chart** with aligned start and end timestamps
- Step-by-step **Round Robin Quantum Trace** showing each time slice, executed units, and remaining burst time
- Automatic calculation of **CT**, **TAT**, **WT**, **RT**, and overall averages

## How to Run

1. Install Python 3.10 or newer.
2. Download or clone this repository.
3. Open a terminal in the project folder (`Group-9-CPU-SCHEDULING-PT101`) and run:

```bash
python main.py
```

In VS Code or another IDE, open the project folder, open `main.py`, and run it in the integrated terminal.

Full instructions are available in [USER_GUIDE.md](USER_GUIDE.md).

## Menu

| Option | What it does |
|---|---|
| 1 | Run FCFS (First-Come, First-Served) |
| 2 | Run SJF (Non-Preemptive Shortest Job First) |
| 3 | Run SRTF (Preemptive Shortest Remaining Time First) |
| 4 | Run Round Robin (prompts for Time Quantum `>= 1`) |
| 5 | Compare All Algorithms (`Avg TAT`, `Avg WT`, and `Avg RT` summary table) |
| 6 | Re-enter Processes (replace the current workload) |
| 0 | Exit |

## Sample Run

Entering 3 processes (`P1`: AT=`0`, BT=`6`; `P2`: AT=`2`, BT=`4`; `P3`: AT=`4`, BT=`2`) and running **SJF** (`Option 2`):

```text
==============================================================
Algorithm: SJF (Non-Preemptive Shortest Job First)
==============================================================

Gantt Chart:
| P1 (0-6) | P3 (6-8) | P2 (8-12) |
0          6          8           12

Process Metrics:
PID     AT      BT      CT      TAT     WT      RT      
--------------------------------------------------------
P1      0       6       6       6       0       0       
P2      2       4       12      10      6       6       
P3      4       2       8       4       2       2       
--------------------------------------------------------
Average Turnaround Time (TAT): 6.67
Average Waiting Time (WT):     2.67
Average Response Time (RT):    2.67
```

Running **Round Robin** (`Option 4`, Time Quantum = `2`) on `P1` (AT=`0`, BT=`5`), `P2` (AT=`1`, BT=`3`), `P3` (AT=`2`, BT=`1`):

```text
==============================================================
Algorithm: Round Robin (Quantum = 2)
==============================================================

Gantt Chart:
| P1 (0-2) | P2 (2-4) | P3 (4-5) | P1 (5-7) | P2 (7-8) | P1 (8-9) |
0          2          4          5          7          8          9

Round Robin Step Trace:
Step  PID     Time Slice    Executed  Remaining BT  
----------------------------------------------------
1     P1      0 -> 2        2         3             
2     P2      2 -> 4        2         1             
3     P3      4 -> 5        1         0             
4     P1      5 -> 7        2         1             
5     P2      7 -> 8        1         0             
6     P1      8 -> 9        1         0             

Process Metrics:
PID     AT      BT      CT      TAT     WT      RT      
--------------------------------------------------------
P1      0       5       9       9       4       0       
P2      1       3       8       7       4       1       
P3      2       1       5       3       2       2       
--------------------------------------------------------
Average Turnaround Time (TAT): 6.33
Average Waiting Time (WT):     3.33
Average Response Time (RT):    1.00
```

Comparing all algorithms (`Option 5`, Time Quantum = `2`) on `P1` (AT=`0`, BT=`6`), `P2` (AT=`2`, BT=`4`), `P3` (AT=`4`, BT=`2`):

```text
====================================================================
ALGORITHM COMPARISON SUMMARY
====================================================================
Algorithm                                 Avg TAT   Avg WT    Avg RT    
--------------------------------------------------------------------
FCFS (First-Come, First-Served)            7.33      3.33      3.33      
SJF (Non-Preemptive Shortest Job First)   6.67      2.67      2.67      
SRTF (Preemptive Shortest Remaining Time First)6.67      2.67      2.67      
Round Robin (Quantum = 2)                 8.00      4.00      1.33      
====================================================================
```

## How It Works

| Metric | Formula / Meaning |
|---|---|
| `AT` (Arrival Time) | Timestamp when the process enters the ready queue |
| `BT` (Burst Time) | Total CPU execution time required by the process |
| `CT` (Completion Time) | Timestamp when the process finishes execution |
| `TAT` (Turnaround Time) | $\text{CT} - \text{AT}$ (total time spent from arrival to completion) |
| `WT` (Waiting Time) | $\text{TAT} - \text{BT}$ (total time spent waiting in the ready queue) |
| `RT` (Response Time) | $\text{First Start Time} - \text{AT}$ (time from arrival until first CPU execution) |

**Scheduling & Tie-Breaking Rules**

1. **Idle Handling:** If no process has arrived by the current simulation clock, the CPU advances to the next earliest Arrival Time and records an `IDLE` block.
2. **Tie-Breaking (SJF & SRTF):** When two or more ready processes share the same Burst Time or Remaining Time, ties are broken by earliest **Arrival Time (`AT`)**, then ascending **Process ID (`PID`)**.
3. **Queue Re-Entry (Round Robin):** Any new processes arriving at or before the end of the current time slice are enqueued into the ready queue *before* an unfinished running process is re-added to the back of the queue.

## Testing

Eight test cases (`TC1`–`TC8`) cover FCFS, Non-Preemptive SJF, Preemptive SRTF (with CPU idle time), Round Robin (with quantum step trace), Compare All, workload re-entry, invalid input handling, and invalid menu selection. Each test lists the typed inputs, expected lines, and captured terminal output. See [TESTING.md](TESTING.md).

## Project Structure

```text
Group-9-CPU-SCHEDULING-PT101/
├── algorithms/
│   ├── __init__.py          # Package initializer
│   ├── fcfs.py              # First-Come, First-Served logic
│   ├── sjf.py               # Non-Preemptive Shortest Job First logic
│   ├── srtf.py              # Preemptive Shortest Remaining Time First logic
│   └── round_robin.py       # Round Robin logic with quantum trace
├── main.py                  # Console entry point, menu loop, and ASCII table/Gantt renderer
├── README.md                # Project overview and documentation
├── USER_GUIDE.md            # How to run, what to type, and how to read the output
├── TESTING.md               # Test cases with expected and actual results
└── .gitignore               # Ignores __pycache__/ and local temporary files
```

## Members

- Calingasan, Yael John P.
- Mercado, Jove
- Panganiban, Jhanel
- Panganiban, Kerk Daniel

## Academic Information

**Course:** PT 101 - Platform Technologies  
**Section:** BSIT-2108  
**Institution:** Batangas State University - Alangilan Campus  
**Academic Year:** 2026-2027  

## Disclosure of Assistance and Tools

<<<<<<< HEAD
This project was developed with the assistance of an AI tool (Gemini, by Google), which helped structure the modular codebase, console interface, and documentation. All group members reviewed, ran, and verified the algorithms and test cases and are responsible for understanding and explaining the implementation.
=======
## Supported Algorithms & Metrics

* **Algorithms:** FCFS, Non-Preemptive SJF, Preemptive SRTF, and Round Robin (with quantum step trace).
* **Calculated Metrics:**
  * **Completion Time (`CT`):** Timestamp when the process finishes execution.
  * **Turnaround Time (`TAT`):** $\text{TAT} = \text{CT} - \text{AT}$
  * **Waiting Time (`WT`):** $\text{WT} = \text{TAT} - \text{BT}$
  * **Response Time (`RT`):** $\text{RT} = \text{First Start Time} - \text{AT}$
  * **Summary Averages:** Average `TAT`, Average `WT`, and Average `RT` printed alongside an ASCII Gantt chart timeline.
>>>>>>> c3201f5e3776bfa3f8bc80230ac21aa2f6f2cc89
