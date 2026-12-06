<div align="center">

<img src="assets/Deadlock-Handler-cover-rounded.png" alt="Deadlock Handler cover" width="100%" />

# Deadlock Handler

**The Banker's algorithm safety check in C++: read the Allocation, Maximum and Available matrices, compute Need, and decide whether every process can still finish without a deadlock.**

<p>
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/CMake-064F8C?style=for-the-badge&logo=cmake&logoColor=white" alt="CMake" />
</p>

<a href="https://khaledashraf.vercel.app/en/projects/deadlock-handler"><b>Portfolio</b></a> &nbsp;•&nbsp; <a href="https://github.com/KhaledAshrafH/Deadlock-Handler/issues"><b>Report an Issue</b></a>

</div>

---

## 📖 About

**Deadlock Handler** implements the **safety check of the Banker's algorithm**, the classic way an operating system *avoids* deadlock. Given how many resources each process **holds**, the **most** it may ever ask for, and what is **free** right now, it works out what each process still **needs**. It then decides whether there is an order in which every process can finish. If there is, the state is **safe**.

It was written for Assignment 1 of the *Advanced Operating Systems* course (2021–2022) at FCAI, Cairo University. The brief is [`CS342-A1-DeadLock(1).pdf`](CS342-A1-DeadLock%281%29.pdf).

| | |
|---|---|
| 📥 **Input** | Number of processes *n* and resource types *m*, then Allocation (*n × m*), Maximum (*n × m*) and Available (*m*), all from standard input |
| 🧮 **Computes** | Need = Maximum − Allocation, printed as a matrix |
| ✅ **Decides** | `Safe State` or `Not Safe State` |
| 📂 **Sample data** | `files/allocate.txt`, `files/max.txt`, `files/available.txt` (5 processes, 3 resources) |

## 🔄 How It Works

```mermaid
flowchart TB
    A[Read n, m<br/>Allocation · Maximum · Available] --> B[Need = Maximum − Allocation]
    B --> C[Work = Available<br/>Finish = false for all]
    C --> D{Next unfinished process P<br/>with Need ≤ Work?}
    D -- yes --> E[Work += Allocation of P<br/>Finish P = true]
    E --> D
    D -- none left --> F{All finished?}
    F -- yes --> G[Safe State]
    F -- no --> H[Not Safe State]
```

**Worked example** (the textbook case: 5 processes, resources A B C, Available = `3 3 2`):

| Process | Allocation | Maximum | Need |
|:-:|:-:|:-:|:-:|
| P0 | 0 1 0 | 7 5 3 | 7 4 3 |
| P1 | 2 0 0 | 3 2 2 | 1 2 2 |
| P2 | 3 0 2 | 9 0 2 | 6 0 0 |
| P3 | 2 1 1 | 2 2 2 | 0 1 1 |
| P4 | 0 0 2 | 4 3 3 | 4 3 1 |

Scanning in order, the loop finishes **P1** (Work → 5 3 2), **P3** (→ 7 4 3), **P4** (→ 7 4 5), **P0** (→ 7 5 5) and **P2** (→ 10 5 7), so the state is **safe**:

```text
Enter Number of Processes : Enter Number of Resources : Enter Matrix Allocated:
Enter Matrix Maximum:
Enter Matrix Available:
7 4 3
1 2 2
6 0 0
0 1 1
4 3 1
Safe Staaaaaaaaaaaaaaaaaaaaaaaaaaaaate
```

> [!NOTE]
> **The committed sample is not the textbook case.** The first row of [`files/max.txt`](files/max.txt) is `50 5 3` instead of `7 5 3`, so P0 needs 50 units of A. No order can satisfy it, and the program prints **Not Safe State**. Change it to `7 5 3` to get the safe result above.

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Language** | C++14 (standard library only) |
| **Build** | CMake 3.19+, or a single `g++` command |
| **Concepts** | Banker's algorithm (safety check), Deadlock avoidance, Need = Maximum − Allocation, Dynamically allocated 2-D arrays |

## 📁 Project Structure

```text
Deadlock-Handler
├── main.cpp                   # reads n and m, runs the check, prints the verdict
├── Banker.h                   # Banker class: Read, calcNeed, displayNeed, CheckSafeState
├── CMakeLists.txt             # builds an executable named "1"
├── files/
│   ├── allocate.txt           # 5 × 3 Allocation matrix
│   ├── max.txt                # 5 × 3 Maximum matrix (first row 50 5 3)
│   └── available.txt          # Available vector: 3 3 2
└── CS342-A1-DeadLock(1).pdf   # assignment brief
```

## 🚀 Getting Started

**Prerequisites:** a C++14 compiler (and CMake 3.19+ if you use it).

```bash
git clone https://github.com/KhaledAshrafH/Deadlock-Handler.git
cd Deadlock-Handler
g++ -std=c++14 -o banker main.cpp
```

Type the values when asked, or feed the sample files:

```bash
(echo 5; echo 3; cat files/allocate.txt; echo; cat files/max.txt; echo; cat files/available.txt; echo) | ./banker
```

With CMake: `cmake -S . -B build && cmake --build build`, then run `./build/1`.

## 📄 License

Distributed under the **MIT License**. See [`LICENSE.md`](LICENSE.md) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/KhaledAshrafH">Khaled Ashraf</a> &nbsp;·&nbsp; <a href="https://khaledashraf.vercel.app/en">Portfolio</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/5aleda4rf">LinkedIn</a></sub>
  <br />
  <sub>If you find this project useful, consider giving it a ⭐</sub>
</div>
