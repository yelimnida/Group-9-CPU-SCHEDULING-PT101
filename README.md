# Group 9 — CPU Scheduling Simulator

A modular, command-line CPU Scheduling Simulator written in Python for **PT 101 (Platform Technologies)**. The tool allows users to input custom process workloads, simulate four core scheduling policies, inspect step-by-step execution timelines, and compare performance metrics directly in the terminal.

---

## Team Roster (Group 9)

* **Calingasan, Yael John P.**
* **Mercado, Jove**
* **Panganiban, Jhanel**
* **Panganiban, Kerk Daniel**

**Course & Institution:** PT 101 – Platform Technologies | Batangas State University – Alangilan Campus (AY 2026–2027)

---

## Project Architecture

Instead of placing everything inside a single script, the codebase separates user I/O from scheduling logic:

```text
Group-9-CPU-SCHEDULING-PT101/
├── algorithms/
│   ├── __init__.py          # Makes algorithms importable as a package
│   ├── fcfs.py              # First-Come, First-Served scheduling logic
│   ├── sjf.py               # Non-Preemptive Shortest Job First logic
│   ├── srtf.py              # Preemptive Shortest Remaining Time First logic
│   └── round_robin.py       # Round Robin time-quantum logic & trace builder
├── main.py                  # Terminal UI, input validation, and ASCII reporting
├── README.md                # Project summary, architecture, and quickstart
├── USER_GUIDE.md            # Detailed walkthrough of commands, inputs, and metrics
├── TESTING.md               # Verification test suite and captured terminal logs
└── .gitignore               # Excludes Python cache files (__pycache__)
```

---

## Implemented Scheduling Policies

1. **First-Come, First-Served (`fcfs.py`)** — Non-preemptive; dispatches processes strictly in the order they arrive in the ready queue.
2. **Shortest Job First (`sjf.py`)** — Non-preemptive; selects the available process with the shortest total CPU burst time.
3. **Shortest Remaining Time First (`srtf.py`)** — Preemptive; checks at every time unit whether a newly arrived job has less remaining time than the active process and preempts if needed.
4. **Round Robin (`round_robin.py`)** — Preemptive; assigns each process a fixed CPU slice (Time Quantum) in circular order and logs every execution slice.

---

## Getting Started

### Environment Requirements
* **Python 3.10 or higher** (uses only built-in Python libraries; no `pip install` needed).

### Launching the Application
Clone or download this repository, open a terminal inside the project directory, and run:

```bash
python main.py
```

For full instructions on menu navigation, input rules, and reading the charts, refer to **[USER_GUIDE.md](USER_GUIDE.md)**.

---

## Example Terminal Output

Running **SRTF (`[3]`)** on a workload with delayed arrivals (`P1`: AT=2, BT=6; `P2`: AT=3, BT=2; `P3`: AT=5, BT=1):

```text
==============================================================
Algorithm: SRTF (Preemptive Shortest Remaining Time First)
==============================================================

Gantt Chart:
| IDLE (0-2) | P1 (2-3) | P2 (3-5) | P3 (5-6) | P1 (6-11) |
0            2          3          5          6           11

Process Metrics:
PID     AT      BT      CT      TAT     WT      RT      
--------------------------------------------------------
P1      2       6       11      9       3       0       
P2      3       2       5       2       0       0       
P3      5       1       6       1       0       0       
--------------------------------------------------------
Average Turnaround Time (TAT): 4.00
Average Waiting Time (WT):     1.00
Average Response Time (RT):    0.00
```

---

## Evaluation Metrics & Scheduling Rules

* **Completion Time ($\text{CT}$):** Timestamp when a process finishes its entire burst.
* **Turnaround Time ($\text{TAT}$):** Total time from arrival to completion ($\text{TAT} = \text{CT} - \text{AT}$).
* **Waiting Time ($\text{WT}$):** Total time spent waiting in the ready queue ($\text{WT} = \text{TAT} - \text{BT}$).
* **Response Time ($\text{RT}$):** Wait time before a process receives the CPU for the very first time ($\text{RT} = \text{First Start Time} - \text{AT}$).
* **CPU Idle Handling:** Whenever no process has arrived by the current clock tick, the simulator inserts an `IDLE` block until the next arrival.
* **Tie-Breaking:** Identical burst or remaining times in SJF/SRTF are resolved by earliest Arrival Time ($\text{AT}$), then ascending Process ID ($\text{PID}$).

---

## Quality Assurance & Testing

All four algorithms and input validation rules have been verified against hand-computed benchmarks. Full input scripts, expected outputs, and terminal captures are documented in **[TESTING.md](TESTING.md)**.

---

## Acknowledgment of Tools

Portions of the code structure and technical documentation were drafted and refined with the assistance of Google Gemini. All group members reviewed, tested, and verified every module to ensure complete understanding of the implementation.