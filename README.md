# ⚙️ Batch Process Monitor

Batch Process Monitor is an operating systems project that simulates CPU process scheduling and process lifecycle management. The system implements **First Come First Serve (FCFS)** and **Round Robin (RR)** scheduling algorithms while demonstrating core operating system concepts such as process creation, context switching, inter-process communication, and signal handling using the C programming language.

---

## 🚀 Features

- 🖥️ Implementation of FCFS CPU scheduling
- 🔄 Round Robin scheduling with configurable time quantum
- 📋 Process Control Block (PCB) management
- 📑 Queue-based job scheduling
- ⚡ Process creation using `fork()`
- ▶️ Program execution using `execvp()`
- ⏳ Process synchronization using `waitpid()`
- ❌ Process termination using `kill()`
- 📡 Signal handling for process control
- ⌛ Timer-based preemption simulation
- 🔀 Context switching simulation
- 🔗 Inter-process communication concepts

---

## 🛠️ Tech Stack

### Programming Language
- C

### Operating System Concepts
- CPU Scheduling
- Process Management
- Process Control Blocks (PCB)
- Context Switching
- Inter-Process Communication (IPC)
- Signal Handling

### Linux System Calls
- `fork()`
- `execvp()`
- `waitpid()`
- `kill()`
- `signal()`
- `alarm()`
- `sleep()`

### Development Environment
- GCC Compiler
- Linux / Ubuntu

---

## 📂 Project Structure

```
Batch-Process-Monitor/
│
├── src/
│   ├── scheduler.c
│   ├── fcfs.c
│   ├── round_robin.c
│   ├── process_manager.c
│   ├── pcb.c
│   ├── signal_handler.c
│   └── timer.c
│
├── include/
│   ├── pcb.h
│   ├── scheduler.h
│   └── process.h
│
├── sample_jobs/
├── Makefile
└── README.md
```

---

## ✨ Key Functionalities

### FCFS Scheduling
- Executes processes in the order they arrive.
- Simulates non-preemptive CPU scheduling.

### Round Robin Scheduling
- Supports configurable time quantum.
- Demonstrates timer-based process preemption.
- Simulates fair CPU allocation among processes.

### Process Control Block (PCB)
- Stores process ID, state, priority, burst time, and execution status.
- Maintains process lifecycle information.

### Process Management
- Creates child processes using `fork()`.
- Executes programs using `execvp()`.
- Waits for process completion with `waitpid()`.
- Terminates processes using `kill()`.

### Signal Handling
- Handles UNIX signals for process coordination.
- Simulates interrupts and scheduling events.

### Context Switching
- Demonstrates switching between runnable processes.
- Simulates CPU scheduling behavior.

---

## ⚙️ Installation

### Clone the repository

```bash
git clone https://github.com/your-username/Batch-Process-Monitor.git
```

Navigate to the project directory

```bash
cd Batch-Process-Monitor
```

### Compile the project

```bash
make
```

Or compile manually

```bash
gcc src/*.c -o batch_monitor
```

### Run the program

```bash
./batch_monitor
```

---

## 📊 Project Workflow

1. Load batch jobs
2. Create Process Control Blocks (PCBs)
3. Insert processes into the scheduling queue
4. Execute using FCFS or Round Robin
5. Simulate timer interrupts and context switching
6. Manage processes with Linux system calls
7. Display execution statistics and process states

---

## 📈 Scheduling Algorithms

### First Come First Serve (FCFS)
- Non-preemptive scheduling
- Executes processes in arrival order
- Simple and efficient for batch workloads

### Round Robin (RR)
- Preemptive scheduling
- Configurable time quantum
- Fair CPU sharing among processes
- Reduced response time for interactive tasks

---

## 📸 Screenshots

Include screenshots of:

- Process queue initialization
- FCFS scheduling execution
- Round Robin scheduling output
- Process state transitions
- Context switching simulation
- Scheduling statistics

---

## 🎯 Future Enhancements

- Priority Scheduling
- Shortest Job First (SJF)
- Multi-Level Queue Scheduling
- Multi-Level Feedback Queue (MLFQ)
- Resource allocation simulation
- Deadlock detection and avoidance
- Gantt chart visualization
- Performance metrics dashboard

---

## 👨‍💻 Author

**Mallela Lokesh Reddy**

B.Tech – Computer Science and Engineering

---

## 📄 License

This project is intended for educational purposes to demonstrate operating system concepts, process scheduling algorithms, and Linux process management.
