<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:141E30,50:243B55,100:0072FF&height=250&section=header&text=PREEMPTIVE%20PRIORITY%20SCHEDULING&fontSize=32&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=PYTHON%20%7C%20OPERATING%20SYSTEMS%20%7C%20CPU%20SCHEDULING&descAlignY=60&descSize=14" width="100%">
</p>

<h1 align="center">⚙️ Preemptive Priority CPU Scheduling</h1>

<h3 align="center">A Python-Based Operating System Scheduling Simulator</h3>

<p align="center">
  <b>Process Management • Priority Scheduling • CPU Preemption • Performance Analysis</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Language-Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Domain-Operating%20Systems-0078D4?style=for-the-badge">
  <img src="https://img.shields.io/badge/Algorithm-Preemptive%20Priority-8A2BE2?style=for-the-badge">
  <img src="https://img.shields.io/badge/Interface-Command%20Line-009688?style=for-the-badge">
</p>

<p align="center">
  <a href="https://github.com/shahidazam2020-oss/priority-preemptive-scheduling2/stargazers">
    <img src="https://img.shields.io/github/stars/shahidazam2020-oss/priority-preemptive-scheduling2?style=social">
  </a>
  <a href="https://github.com/shahidazam2020-oss/priority-preemptive-scheduling2/network/members">
    <img src="https://img.shields.io/github/forks/shahidazam2020-oss/priority-preemptive-scheduling2?style=social">
  </a>
  <img src="https://img.shields.io/github/last-commit/shahidazam2020-oss/priority-preemptive-scheduling2?style=flat-square&color=blue">
  <img src="https://img.shields.io/github/repo-size/shahidazam2020-oss/priority-preemptive-scheduling2?style=flat-square&color=success">
  <img src="https://img.shields.io/github/languages/top/shahidazam2020-oss/priority-preemptive-scheduling2?style=flat-square&color=yellow">
</p>

<p align="center">
  <a href="https://github.com/shahidazam2020-oss/priority-preemptive-scheduling2">
    <img src="https://img.shields.io/badge/GitHub-View%20Repository-181717?style=for-the-badge&logo=github">
  </a>
  <a href="https://github.com/shahidazam2020-oss/priority-preemptive-scheduling2/archive/refs/heads/main.zip">
    <img src="https://img.shields.io/badge/Download-Source%20Code-2EA44F?style=for-the-badge&logo=github">
  </a>
</p>

<p align="center">
  <a href="#-overview">Overview</a> •
  <a href="#-features">Features</a> •
  <a href="#-algorithm">Algorithm</a> •
  <a href="#-performance-metrics">Metrics</a> •
  <a href="#-sample-output">Output</a> •
  <a href="#-installation">Installation</a>
</p>

---

# 📑 Table of Contents

- [🌟 Overview](#-overview)
- [🎯 Project Objectives](#-project-objectives)
- [✨ Features](#-features)
- [🧠 Understanding Priority Scheduling](#-understanding-priority-scheduling)
- [⚙️ Algorithm](#️-algorithm)
- [🔄 Scheduling Workflow](#-scheduling-workflow)
- [📊 Performance Metrics](#-performance-metrics)
- [🧪 Sample Input](#-sample-input)
- [📈 Sample Results](#-sample-results)
- [🖥️ Sample Output](#️-sample-output)
- [⚠️ Starvation](#️-starvation)
- [🏗️ Algorithm Architecture](#️-algorithm-architecture)
- [🛠️ Technology Stack](#️-technology-stack)
- [📁 Repository Structure](#-repository-structure)
- [⚙️ Installation](#️-installation)
- [🚀 How to Run](#-how-to-run)
- [🔍 Code Explanation](#-code-explanation)
- [🧪 Testing and Validation](#-testing-and-validation)
- [📌 Key Observations](#-key-observations)
- [⚠️ Limitations](#️-limitations)
- [🚀 Future Improvements](#-future-improvements)
- [📚 Learning Outcomes](#-learning-outcomes)
- [🤝 Contributions](#-contributions)
- [📜 License](#-license)
- [👨‍💻 About the Developer](#-about-the-developer)
- [🔗 Connect With Me](#-connect-with-me)

---

# 🌟 Overview

The **Preemptive Priority CPU Scheduling** project is a Python-based implementation of a CPU scheduling algorithm used in Operating Systems.

**The algorithm assigns a priority value to each process and selects the highest-priority available process for CPU execution.**

**Unlike non-preemptive scheduling, a currently running process can be interrupted when a newly arrived process has a higher priority.**

**This implementation simulates process execution and calculates important scheduling performance metrics, including:**

- Completion Time (CT)
- Turnaround Time (TAT)
- Waiting Time (WT)
- Average Waiting Time
- Average Turnaround Time

**The program accepts process information through the terminal and displays the calculated scheduling results.**

## 📌 Project Information

| Attribute | Description |
|---|---|
| Project Name | Preemptive Priority CPU Scheduling |
| Developer | Shahid Azam |
| Programming Language | Python |
| Project Domain | Operating Systems |
| Algorithm | Preemptive Priority Scheduling |
| Execution Environment | Command Line |
| Input Method | Interactive Terminal Input |
| Output Method | Terminal Results |
| Main File | `python3 priority_preemptive.py` |
| Repository | GitHub |

## 🎯 Project Vision

**To demonstrate the working principles of preemptive priority scheduling through a practical Python implementation and understand how operating systems allocate CPU time among competing processes.**

---

# 🎯 Project Objectives

- Understand CPU scheduling fundamentals.
- Implement preemptive priority scheduling in Python.
- Simulate process arrival and execution.
- Implement priority-based process selection.
- Demonstrate CPU preemption.
- Calculate Completion Time.
- Calculate Turnaround Time.
- Calculate Waiting Time.
- Calculate average scheduling metrics.
- Understand process starvation.
- Explore operating system process management.

---

# ✨ Features

| Feature | Description |
|---|---|
| ⚙️ Preemptive Scheduling | Interrupts a running process when a higher-priority process arrives |
| 🎯 Priority Selection | Selects the available process with the highest priority |
| ⏱️ Arrival Time | Supports different process arrival times |
| 🔄 Burst Time | Supports different CPU burst times |
| 📋 Process Management | Accepts multiple processes |
| 🧮 Completion Time | Calculates process completion time |
| 📊 Turnaround Time | Calculates process turnaround time |
| ⌛ Waiting Time | Calculates process waiting time |
| 📈 Average Waiting Time | Calculates average waiting time |
| 📉 Average Turnaround Time | Calculates average turnaround time |
| 💻 Interactive Input | Accepts process information through the terminal |
| 🖥️ Result Display | Displays scheduling results in tabular form |
| ⚠️ Starvation Demonstration | Explains the starvation problem associated with priority scheduling |

---

# 🧠 Understanding Priority Scheduling

**Priority Scheduling is a CPU scheduling technique in which each process is assigned a priority.**

**The CPU selects the process with the highest priority from the ready queue.**

**In this implementation:**

> **Lower priority number = Higher priority**

## Priority Rule

| Priority Value | Meaning |
|---|---|
| `1` | Highest Priority |
| `2` | High Priority |
| `3` | Medium Priority |
| `4` | Low Priority |
| `5` | Lowest Priority |

### Example

**Consider two processes:**

| Process | Priority |
|---|---:|
| P1 | 3 |
| P2 | 1 |

**Process P2 has a higher priority because its priority number is smaller.**

**Therefore, P2 is selected when both processes are available.**

## Preemptive vs. Non-Preemptive Scheduling

| Aspect | Preemptive Priority | Non-Preemptive Priority |
|---|---|---|
| CPU Interruption | Possible | Not possible during execution |
| Process Selection | Based on available priority | Based on available priority |
| Execution | Can be interrupted | Continues until completion |
| Responsiveness | Higher for newly arrived high-priority processes | Depends on current process completion |
| Implementation | More complex | Relatively simpler |

This repository implements **Preemptive Priority Scheduling**.

---

# ⚙️ Algorithm

**The program follows a time-based scheduling approach.**

## Main Algorithm Steps

1. Read the number of processes.
2. Assign a process ID to each process.
3. Accept Arrival Time.
4. Accept Burst Time.
5. Accept Priority.
6. Initialize the remaining burst time.
7. Start CPU scheduling.
8. Check which processes have arrived.
9. Select the available process with the smallest priority number.
10. Execute the selected process for one time unit.
11. Check whether a higher-priority process has arrived.
12. Preempt the current process when required.
13. Continue until all processes are completed.
14. Calculate Completion Time.
15. Calculate Turnaround Time.
16. Calculate Waiting Time.
17. Display the final results and average metrics.

## Algorithm Pseudocode

```text
START

INPUT number_of_processes

FOR each process:
    INPUT arrival_time
    INPUT burst_time
    INPUT priority

    remaining_time = burst_time

SET current_time = 0
SET completed = 0

WHILE completed < number_of_processes:

    current_process = NONE
    highest_priority = INFINITY

    FOR each process:

        IF arrival_time <= current_time
           AND remaining_time > 0:

            IF priority < highest_priority:

                highest_priority = priority
                current_process = process

    IF current_process is NONE:

        current_time = current_time + 1

    ELSE:

        remaining_time = remaining_time - 1
        current_time = current_time + 1

        IF remaining_time == 0:

            completion_time = current_time
            turnaround_time = completion_time - arrival_time
            waiting_time = turnaround_time - burst_time

            completed = completed + 1

DISPLAY process results

CALCULATE average waiting time
CALCULATE average turnaround time

END
```

---

# 🔄 Scheduling Workflow

**The following diagram illustrates the scheduling process.**

```mermaid
flowchart TD
    A["Start"]
    B["Enter Number of Processes"]
    C["Enter Arrival Time"]
    D["Enter Burst Time"]
    E["Enter Priority"]
    F["Initialize Remaining Burst Time"]
    G["Check Available Processes"]
    H{"Process Available?"}
    I["Select Highest Priority Process"]
    J["Execute for One Time Unit"]
    K{"Process Completed?"}
    L["Calculate CT, TAT and WT"]
    M{"All Processes Completed?"}
    N["Calculate Average Metrics"]
    O["Display Scheduling Results"]
    P["End"]
    Q["Increment CPU Time"]

    A --> B --> C --> D --> E --> F --> G
    G --> H
    H -- No --> Q
    Q --> G
    H -- Yes --> I --> J --> K
    K -- Yes --> L --> M
    K -- No --> G
    M -- No --> G
    M -- Yes --> N --> O --> P
```

## Process Execution Logic

```mermaid
flowchart TD
    A["New Process Arrives"]
    B["Check Current Ready Processes"]
    C["Compare Priority Values"]
    D{"New Process Has Higher Priority?"}
    E["Preempt Current Process"]
    F["Continue Current Process"]
    G["Execute Selected Process"]
    H["Update Remaining Burst Time"]

    A --> B --> C --> D
    D -- Yes --> E --> G
    D -- No --> F --> G
    G --> H
```

---

# 📊 Performance Metrics

**The program calculates three main process scheduling metrics and two average performance values.**

## 1. Completion Time (CT)

**Completion Time represents the time at which a process finishes execution.**

```text
CT = Time at which the process completes
```

## 2. Turnaround Time (TAT)

**Turnaround Time represents the total time between process arrival and completion.**

**Formula:**

```text
TAT = CT - AT
```

Where:

- CT = Completion Time
- AT = Arrival Time

## 3. Waiting Time (WT)

**Waiting Time represents the total time a process spends waiting for CPU execution.**

**Formula:**

```text
WT = TAT - BT
```

Where:

- TAT = Turnaround Time
- BT = Burst Time

## 4. Average Waiting Time

**The average waiting time represents the mean waiting time of all processes.**

**Formula:**

```text
Average WT = Sum of Waiting Times / Number of Processes
```

## 5. Average Turnaround Time

**The average turnaround time represents the mean turnaround time of all processes.**

**Formula:**

```text
Average TAT = Sum of Turnaround Times / Number of Processes
```

## Metrics Summary

| Metric | Formula |
|---|---|
| Completion Time | Time at process completion |
| Turnaround Time | CT - AT |
| Waiting Time | TAT - BT |
| Average Waiting Time | ΣWT / N |
| Average Turnaround Time | ΣTAT / N |

---

# 🧪 Sample Input

**The following sample dataset is used in the project's existing README.**

| PID | Arrival Time (AT) | Burst Time (BT) | Priority |
|---|---:|---:|---:|
| P1 | 0 | 10 | 3 |
| P2 | 2 | 5 | 1 |
| P3 | 4 | 3 | 4 |
| P4 | 6 | 8 | 2 |
| P5 | 8 | 1 | 5 |

## Sample Input Format

```text
Enter number of processes: 5

Process 1
Arrival Time: 0
Burst Time: 10
Priority: 3

Process 2
Arrival Time: 2
Burst Time: 5
Priority: 1

Process 3
Arrival Time: 4
Burst Time: 3
Priority: 4

Process 4
Arrival Time: 6
Burst Time: 8
Priority: 2

Process 5
Arrival Time: 8
Burst Time: 1
Priority: 5
```

---

# 📈 Sample Results

**The following results correspond to the sample dataset.**

| PID | AT | BT | Priority | CT | TAT | WT |
|---|---:|---:|---:|---:|---:|---:|
| P1 | 0 | 10 | 3 | 23 | 23 | 13 |
| P2 | 2 | 5 | 1 | 7 | 5 | 0 |
| P3 | 4 | 3 | 4 | 26 | 22 | 19 |
| P4 | 6 | 8 | 2 | 15 | 9 | 1 |
| P5 | 8 | 1 | 5 | 27 | 19 | 18 |

## Average Performance

| Performance Metric | Result |
|---|---:|
| Average Waiting Time | 10.20 |
| Average Turnaround Time | 15.60 |

**These values are calculated from the sample dataset above.**

---

# 🖥️ Sample Output

**The repository includes an actual program output screenshot.**

<p align="center">
  <img src="Program-Output.PNG" alt="Preemptive Priority CPU Scheduling Program Output" width="90%">
</p>

<p align="center">
  <b>Figure: Terminal output of the Preemptive Priority Scheduling implementation.</b>
</p>

---

# ⚠️ Starvation

One important limitation of Priority Scheduling is **Starvation**.

**Starvation occurs when a low-priority process waits for an excessively long time because higher-priority processes continue to arrive.**

## Example

```text
High Priority Process
        |
        v
      CPU
        |
        v
High Priority Process
        |
        v
      CPU
        |
        v
High Priority Process
        |
        v
      CPU
        |
        v
Low Priority Process
        |
        v
     Waiting...
```

## Why Does Starvation Occur?

- Higher-priority processes are selected first.
- Lower-priority processes may remain in the ready queue.
- Continuous arrival of higher-priority processes can delay lower-priority execution.

## Possible Solution: Aging

**Aging is a technique that gradually increases the priority of waiting processes.**

**This can help prevent indefinite waiting.**

**Note:** Aging is discussed as a possible solution; it is not currently implemented in this repository.

---

# 🏗️ Algorithm Architecture

**The implementation uses Python lists to maintain process information and scheduling state.**

## Data Structures

| Variable | Purpose |
|---|---|
| `pid` | Stores process IDs |
| `arrival` | Stores arrival times |
| `burst` | Stores original burst times |
| `priority` | Stores process priorities |
| `remaining` | Stores remaining burst times |
| `completion` | Stores completion times |
| `waiting` | Stores waiting times |
| `turnaround` | Stores turnaround times |

## Scheduling Architecture

```mermaid
flowchart TD
    A["Python Program"]
    B["Process Input"]
    C["Process Data Lists"]
    D["Ready Process Selection"]
    E["Priority Comparison"]
    F["CPU Execution"]
    G["Remaining Time Update"]
    H["Completion Detection"]
    I["Metric Calculation"]
    J["Terminal Results"]

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J
```

---

# 🛠️ Technology Stack

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Operating%20Systems-0078D4?style=for-the-badge">
  <img src="https://img.shields.io/badge/CPU%20Scheduling-8A2BE2?style=for-the-badge">
  <img src="https://img.shields.io/badge/Command%20Line-000000?style=for-the-badge&logo=windowsterminal&logoColor=white">
</p>

| Technology | Purpose |
|---|---|
| Python | Algorithm implementation |
| Python Lists | Process information storage |
| Command Line | Interactive input and output |
| Operating Systems | CPU scheduling concepts |
| Mathematical Calculations | Scheduling performance metrics |

## Technical Concepts

- Process Scheduling.
- Priority-Based Scheduling.
- CPU Preemption.
- Ready Queue Management.
- Process Execution.
- Time-Based Simulation.
- Scheduling Performance Analysis.

---

# 📁 Repository Structure

**The current GitHub repository contains the following files:**

```text
priority-preemptive-scheduling2/
│
├── Program-Output.PNG
│
├── python3 priority_preemptive.py
│
└── README.md
```

## File Description

| File | Description |
|---|---|
| `python3 priority_preemptive.py` | Main Python implementation |
| `Program-Output.PNG` | Program execution screenshot |
| `README.md` | Project documentation |

---

# ⚙️ Installation

## Requirements

**Before running the project, ensure you have:**

- Python 3 installed.
- A code editor such as VS Code (optional).
- Command Prompt or Terminal.
- Git installed (optional).

## Step 1 — Install Python

**Download Python from:**

https://www.python.org/downloads/

Verify installation:

```bash
python --version
```

Or:

```bash
python3 --version
```

## Step 2 — Clone Repository

```bash
git clone https://github.com/shahidazam2020-oss/priority-preemptive-scheduling2.git
```

## Step 3 — Navigate to Project

```bash
cd priority-preemptive-scheduling2
```

---

# 🚀 How to Run

**The main Python file currently contains spaces in its filename.**

## Windows

```bash
python "python3 priority_preemptive.py"
```

## Linux / macOS

```bash
python3 "python3 priority_preemptive.py"
```

## Alternative: Rename the Python File

**For easier execution, you can rename:**

```text
python3 priority_preemptive.py
```

To:

```text
priority_preemptive.py
```

Then run:

```bash
python priority_preemptive.py
```

## Enter Process Information

The program requests:

1. Number of processes.
2. Arrival Time.
3. Burst Time.
4. Priority.

**After receiving the information, the program executes the scheduling simulation and displays the calculated results.**

---

# 🔍 Code Explanation

**The implementation uses a time-based simulation.**

## 1. Process Input

**The program accepts the number of processes and their information.**

```python
n = int(input("Enter number of processes: "))
```

## 2. Process Information Storage

**Python lists store process information.**

```python
pid = []
arrival = []
burst = []
priority = []
remaining = []
```

## 3. Process Selection

**The program checks which processes have arrived and still have remaining execution time.**

```python
if arrival[i] <= time and remaining[i] > 0:
```

**It then selects the process with the smallest priority value.**

```python
if priority[i] < highest_priority:
    highest_priority = priority[i]
    current = i
```

## 4. CPU Execution

**The selected process executes for one time unit.**

```python
remaining[current] -= 1
time += 1
```

**This allows the algorithm to reconsider process priorities at each time unit.**

## 5. Completion Time

When a process finishes:

```python
completion[current] = time
```

## 6. Turnaround Time

```python
turnaround[current] = completion[current] - arrival[current]
```

## 7. Waiting Time

```python
waiting[current] = turnaround[current] - burst[current]
```

## 8. Average Metrics

**The program calculates the average waiting and turnaround times.**

```python
Average_WT = total_wt / n

Average_TAT = total_tat / n
```

---

# 🧪 Testing and Validation

**Testing is important to verify the correctness of CPU scheduling calculations.**

## Recommended Test Cases

| Test Case | Scenario | Expected Behavior |
|---|---|---|
| TC01 | Single process | Process completes successfully |
| TC02 | Multiple processes | All processes are scheduled |
| TC03 | Different priorities | Highest-priority available process executes |
| TC04 | Different arrival times | Processes execute only after arrival |
| TC05 | Higher-priority process arrives | Current lower-priority process is preempted |
| TC06 | Equal priorities | First encountered eligible process is selected |
| TC07 | CPU idle time | Simulation advances until a process arrives |
| TC08 | Zero burst time | Requires input validation |

**These are suggested tests, not a claim that automated tests are included in the repository.**

---

# 📌 Key Observations

## 1. Higher Priority Processes

**Processes with smaller priority numbers are selected before lower-priority processes when both are available.**

## 2. Process Preemption

**A newly arrived higher-priority process can interrupt the currently running process.**

## 3. Waiting Time

**Lower-priority processes may experience longer waiting times.**

## 4. Starvation

**Continuous arrival of high-priority processes can cause starvation.**

## 5. CPU Utilization

**The simulation advances CPU time one unit at a time and waits when no process is available.**

---

# ⚠️ Limitations

| Area | Current Limitation |
|---|---|
| User Interface | Terminal-based interaction |
| Visualization | No generated Gantt chart |
| Response Time | Not currently calculated |
| Aging | Not implemented |
| Input Validation | Additional validation is needed |
| Zero Burst Time | Requires proper input handling |
| Algorithm Comparison | Only preemptive priority scheduling is implemented |
| Data Export | CSV export is not implemented |

---

# 🚀 Future Improvements

**The following features could extend the project.**

## Proposed Development Roadmap

- [ ] 📊 Add Gantt Chart visualization.
- [ ] 📈 Add graphical scheduling analysis.
- [ ] ⏱️ Implement Response Time calculation.
- [ ] ⚖️ Add Aging to reduce starvation.
- [ ] 🔄 Implement Non-Preemptive Priority Scheduling.
- [ ] 🔁 Add Round Robin Scheduling.
- [ ] 📚 Add Shortest Job First Scheduling.
- [ ] 🚀 Add First Come First Serve Scheduling.
- [ ] 🖥️ Develop a graphical user interface.
- [ ] 📄 Export scheduling results to CSV.
- [ ] 📊 Compare multiple CPU scheduling algorithms.
- [ ] 🧪 Add automated test cases.
- [ ] 🔐 Improve input validation.
- [ ] 📉 Generate performance comparison charts.

## Future Development Roadmap

```mermaid
flowchart TD
    A["Current Python Implementation"]
    B["Improve Input Validation"]
    C["Add Gantt Chart"]
    D["Implement Response Time"]
    E["Add Aging"]
    F["Add More Scheduling Algorithms"]
    G["Develop Graphical Interface"]
    H["Advanced CPU Scheduling Simulator"]

    A --> B --> C --> D --> E --> F --> G --> H
```

---

# 📚 Learning Outcomes

**This project provides practical exposure to important Operating Systems concepts.**

## Operating System Concepts

- CPU Scheduling.
- Process Management.
- Ready Queue.
- Process Preemption.
- Priority-Based Scheduling.
- Process Execution.

## Programming Concepts

- Python Programming.
- Lists and Variables.
- Loops and Conditional Statements.
- Input and Output.
- Mathematical Calculations.
- Algorithm Implementation.

## Performance Analysis

- Completion Time.
- Turnaround Time.
- Waiting Time.
- Average Waiting Time.
- Average Turnaround Time.
- Starvation Analysis.

---

# 🤝 Contributions

**Contributions, suggestions, and improvements are welcome.**

## How to Contribute

1. Fork this repository.
2. Clone your fork.
3. Create a new branch.
4. Make your changes.
5. Test the implementation.
6. Commit your changes.
7. Submit a Pull Request.

## Git Commands

```bash
git checkout -b feature/scheduling-improvement

git add .

git commit -m "Improve priority scheduling implementation"

git push origin feature/scheduling-improvement
```

---

# 📜 License

**This project is intended for educational and academic purposes.**

**No formal open-source license file is currently listed in the repository. Permission to redistribute or modify the project should not be assumed.**

---

# 👨‍💻 About the Developer

<h2 align="center">Shahid Azam</h2>

<h3 align="center">Computer Science Researcher | Artificial Intelligence | Python Developer</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Developer-Shahid%20Azam-0072FF?style=for-the-badge&logo=github&logoColor=white">
  <img src="https://img.shields.io/badge/Field-Computer%20Science-8A2BE2?style=for-the-badge">
</p>

I am Shahid Azam, a Computer Science researcher interested in developing practical software solutions and exploring technologies in Artificial Intelligence, Machine Learning, Deep Learning, and Software Development.

This project represents my practical work in Operating Systems and Python-based algorithm implementation.

## 🎓 Academic Background

- MS Computer Science.
- Specialization in Artificial Intelligence.
- Institute of Management Sciences, Peshawar, Pakistan.

## 🔬 Research and Technical Interests

- Artificial Intelligence.
- Machine Learning.
- Deep Learning.
- Python Development.
- Computer Vision.
- Natural Language Processing.
- Operating Systems.
- Algorithm Design.

---

# 🔗 Connect With Me

<p align="center">
  <a href="https://github.com/shahidazam2020-oss">
    <img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white">
  </a>
  <a href="https://www.linkedin.com/in/shahid-azam-mughal-787b58235">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white">
  </a>
  <a href="https://www.researchgate.net/profile/Shahid-Azam-5">
    <img src="https://img.shields.io/badge/ResearchGate-Research-00CCBB?style=for-the-badge&logo=researchgate&logoColor=white">
  </a>
  <a href="https://orcid.org/0009-0001-6825-8863">
    <img src="https://img.shields.io/badge/ORCID-Profile-A6CE39?style=for-the-badge&logo=orcid&logoColor=white">
  </a>
  <a href="https://t.me/shahiduoch">
    <img src="https://img.shields.io/badge/Telegram-Contact-26A5E4?style=for-the-badge&logo=telegram&logoColor=white">
  </a>
</p>

---

# ⭐ Support This Project

**If you find this project useful for learning Operating Systems and CPU Scheduling:**

- ⭐ Star this repository.
- 🍴 Fork the project.
- 🐛 Report issues.
- 💡 Share suggestions.
- 🤝 Contribute improvements.

**Your support and feedback are appreciated!**

---

<p align="center">

### ⚙️ Understand Processes. Optimize Scheduling. Explore Operating Systems.

**Python • CPU Scheduling • Operating Systems • Algorithm Design**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0072FF,50:243B55,100:141E30&height=130&section=footer" width="100%">

**Developed by Shahid Azam**

**Built with ❤️ using Python**

</p>
