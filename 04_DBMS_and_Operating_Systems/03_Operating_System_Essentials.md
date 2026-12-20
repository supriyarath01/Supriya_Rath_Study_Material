# Operating System Essentials

> **Group:** 04 · DBMS and Operating Systems · **Lesson 3 of 4** · **Study time:** about 35 minutes
>
> **You will learn:**
> - what an operating system does, and the difference between a program, a process and a thread
> - process states, the process control block and context switches
> - CPU scheduling (FCFS, SJF, Round Robin, Priority) with a worked example
> - race conditions, mutexes and semaphores, deadlock and starvation
> - memory (paging, virtual memory, thrashing), file systems, and multiprocessing vs multithreading, including Python's GIL

## 1. The big picture, in plain words

An **operating system (OS)**, such as Linux or Windows, is the software that manages a computer's hardware and lets programs share it safely. It decides which program uses the CPU, gives each program its own memory, stores files on disk, and talks to devices like the network card.

The core of the OS is the **kernel**. It runs in **kernel mode**, with full access to the hardware. Normal programs run in **user mode**, with limited access. When a program needs something only the kernel can do, like reading a file, it asks through a **system call**. This split protects the system: a buggy program cannot crash the whole machine.

> 💡 **Analogy:** The OS is the manager of a busy office. It decides whose turn it is to see the boss (the CPU), gives each team its own desk space (memory), keeps the filing cabinets in order (the file system), and makes sure nobody walks into another team's room.

## 2. Program, process and thread

- A **program** is a file of instructions on disk, like `python.exe` or a Java `.jar`. It does nothing by itself.
- A **process** is a running instance of a program. It has its own memory space, open files and at least one thread. Two processes cannot read each other's memory directly.
- A **thread** is a path of execution inside a process. Threads of one process share its memory, which makes them cheap to create and fast to communicate, but also means they can step on each other's data.

> 💡 **Analogy:** A program is a house plan on paper. A process is a house built from it. Threads are the people living in the house and sharing its kitchen.

## 3. Process states, the PCB and context switches

A process moves through states during its life. The diagram shows the five classic states.

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Ready : admitted
    Ready --> Running : scheduler picks it
    Running --> Ready : time slice ends
    Running --> Waiting : waits for disk or network
    Waiting --> Ready : data arrives
    Running --> Terminated : finishes
    Terminated --> [*]
```

- **New:** being created. **Ready:** waiting for a turn on the CPU. **Running:** using the CPU. **Waiting** (or blocked): waiting for something slow, like a disk read. **Terminated:** finished.

The OS keeps a **process control block (PCB)** for every process: its ID, state, program counter (the next instruction), CPU register values, memory information, open files and priority. It is the process's ID card and save file.

A **context switch** happens when the CPU stops one process and starts another. The OS saves the current process's state into its PCB and loads the next one's. Switches make many programs appear to run at once, but each switch costs time and does no useful work, so too many of them slow the system down.

## 4. CPU scheduling

The **scheduler** decides which ready process runs next. Two measures matter: **waiting time** (time spent in the Ready state) and **turnaround time** (from arrival to finish).

| Algorithm | Rule | Good | Bad |
|---|---|---|---|
| **FCFS** (First Come, First Served) | Run in arrival order | Simple, fair order | One long job delays everyone |
| **SJF** (Shortest Job First) | Run the shortest job next | Lowest average waiting time | Needs job lengths; long jobs may starve |
| **Round Robin** | Each process runs for a fixed **time quantum**, then goes to the back of the queue | Responsive, fair | Many context switches if the quantum is small |
| **Priority** | Run the highest-priority process next | Important work goes first | Low-priority jobs may starve |

**Worked example.** Three processes arrive at time 0. Their **burst times** (CPU time needed) are P1 = 6, P2 = 3, P3 = 1. For priority scheduling, P2 has priority 1 (highest), P1 has 2 and P3 has 3. Because all arrive at time 0, waiting time = finish time − burst time.

| Algorithm | Run order (start–end) | Waiting P1, P2, P3 | Average waiting |
|---|---|---|---|
| FCFS | P1 0–6, P2 6–9, P3 9–10 | 0, 6, 9 | 5.00 |
| SJF | P3 0–1, P2 1–4, P1 4–10 | 4, 1, 0 | 1.67 |
| Priority | P2 0–3, P1 3–9, P3 9–10 | 3, 0, 9 | 4.00 |
| Round Robin (quantum 2) | P1 0–2, P2 2–4, P3 4–5, P1 5–7, P2 7–8, P1 8–10 | 4, 5, 4 | 4.33 |

SJF wins on average waiting time, which is why it is the textbook optimum. Round Robin is not the fastest on average, but no process waits long for its first turn, so it suits interactive systems.

> 🎯 **Interview tip:** For a scheduling question, draw the timeline first (who runs from when to when), then compute waiting time = finish − arrival − burst for each process, then average. Talking through the timeline shows clear thinking.

## 5. Race conditions, critical sections, mutexes and semaphores

A **race condition** happens when two threads use shared data at the same time and the result depends on who runs first. `stock += 1` looks like one step but is really three: read, add, write. If two threads both read 25 and both write 26, one update is lost.

The code that touches shared data is the **critical section**. Only one thread at a time may run it. Two tools protect it:

| | Mutex (lock) | Semaphore |
|---|---|---|
| What it is | A lock with one key | A counter of available slots |
| How many threads inside | Exactly one | Up to N |
| Owner | Only the thread that locked it can unlock it | Any thread can signal |
| Example | Updating one stock counter | At most 5 connections to a database at once |

```python
import threading

stock = {"SKU001": 0}
lock = threading.Lock()

def receive_units(times):
    for _ in range(times):
        with lock:                       # only one thread at a time in here
            stock["SKU001"] += 1         # read, add, write: the critical section

threads = [threading.Thread(target=receive_units, args=(100_000,)) for _ in range(4)]
for t in threads:
    t.start()
for t in threads:
    t.join()                             # wait for every thread to finish
print(stock["SKU001"])
```

**Output:**

```text
400000
```

With the lock, four threads each adding 100,000 always give exactly 400,000. Without it, the total could come out lower because of lost updates, and it might differ from run to run.

## 6. Deadlock and starvation

A **deadlock** is a state where processes wait for each other forever, each holding something the other needs.

> 💡 **Analogy:** Two cars on a narrow bridge, each waiting for the other to reverse.

A deadlock needs **all four** of these conditions at the same time:

1. **Mutual exclusion:** a resource can be used by only one process at a time.
2. **Hold and wait:** a process holds one resource while waiting for another.
3. **No preemption:** a resource cannot be taken away; it must be released.
4. **Circular wait:** P1 waits for P2, which waits for P1 (or a longer circle).

Ways to handle it:

- **Prevention:** break one condition. The most practical is to always take resources in the same order, which makes a circular wait impossible.
- **Avoidance:** before granting a resource, check that the system stays in a "safe state". **Banker's algorithm** is the classic method.
- **Detection and recovery:** let deadlocks happen, detect the cycle, and kill or roll back one process. Databases like MySQL InnoDB do this.

**Starvation** is different: a process is ready but never gets its turn, because others keep going first (for example, a low-priority job under priority scheduling). The fix is **aging**: slowly raise the priority of a process the longer it waits.

## 7. Memory: RAM, paging and virtual memory

**RAM** (main memory) is fast but limited and loses its contents when power goes off. **Disk** is large and permanent but thousands of times slower.

- **Virtual memory** gives each process the illusion of its own large, private memory. The OS maps this virtual memory onto real RAM, and onto disk when RAM is full.
- **Paging** splits virtual memory into fixed-size blocks called **pages**, and RAM into blocks of the same size called **frames**. A **page table** records which page sits in which frame. Pages do not need to sit next to each other in RAM.
- A **page fault** happens when a process uses a page that is not in RAM. The OS loads it from disk, which is slow.
- **Thrashing** happens when RAM is so overloaded that the system spends more time swapping pages between RAM and disk than doing real work. Everything crawls. The fix is more RAM or fewer running processes.
- **Segmentation** (brief) splits memory into variable-size, meaningful parts, like code, data and stack, instead of equal-size pages.

> 📌 **Remember:** Page fault = the page is not in RAM, so it must be loaded from disk. Thrashing = so many page faults that the system does almost no useful work.

## 8. File systems (brief)

A **file system** organizes data on disk into files and folders, and tracks where each file's blocks are, who owns it and who may read or write it. Examples are ext4 on Linux and NTFS on Windows. Cloud object storage like Google Cloud Storage looks like a file system but works differently: it has buckets and objects, and folders are just name prefixes.

## 9. Multiprocessing vs multithreading, and Python's GIL

| | Multiprocessing | Multithreading |
|---|---|---|
| Unit | Several processes | Several threads in one process |
| Memory | Separate for each process | Shared |
| Cost | Heavier to create; data must be copied between processes | Light; data is shared directly |
| Failure | One crash does not kill the others | One bad thread can crash the whole process |
| Best for | Heavy CPU work | Waiting work: network calls, disk, APIs |

Python adds one twist. Standard Python has a **GIL** (Global Interpreter Lock): only one thread can run Python code at a time inside a process. So threads help when the work is mostly waiting (downloading files, calling an API), but not for heavy calculations. For CPU-heavy work, use multiple processes (the `multiprocessing` module) or a distributed engine like Spark. Newer Python versions offer an optional build without the GIL, but the standard build still has it.

## 10. Where this shows up on your CV

> 🧾 **On your CV:** "CS Fundamentals: Operating Systems, Database Management Systems (DBMS)"

Operating systems is a core MCA subject, and interviewers use it to check your fundamentals: process vs thread, deadlock, paging. These ideas also explain how your Spark jobs behave: executors are processes, cores run tasks in parallel, and memory pressure causes spills to disk. You will connect them in [OS and DBMS in data engineering](04_OS_And_DBMS_In_Data_Engineering.md).

## Quick recap

- The OS manages CPU, memory, files and devices; the kernel runs in kernel mode, programs in user mode, and they talk through system calls.
- A program is a file; a process is a running program with its own memory; threads share a process's memory.
- Process states: new, ready, running, waiting, terminated; the PCB stores each process's state; context switches cost time.
- FCFS, SJF, Round Robin and Priority trade average waiting time against fairness; SJF has the lowest average waiting time.
- Race conditions corrupt shared data; a mutex lets one thread in, a semaphore lets up to N in.
- Deadlock needs mutual exclusion, hold and wait, no preemption and circular wait; prevent, avoid (Banker's algorithm) or detect it.
- Virtual memory maps pages to RAM frames; a page fault loads a page from disk; thrashing means constant swapping.
- Python's GIL lets one thread run Python code at a time: use threads for waiting work, processes or Spark for CPU work.

## Check yourself

**1. What is the difference between a process and a thread?**

<details>
<summary>Show answer</summary>

A process is a running program with its own memory space. A thread is a path of execution inside a process; threads share the process's memory, so they are lighter but must protect shared data.

</details>

**2. Three jobs arrive at time 0 with burst times 6, 3 and 1. Which algorithm gives the lowest average waiting time, and what is it?**

<details>
<summary>Show answer</summary>

Shortest Job First: run them as 1, 3, 6. Waiting times are 0, 1 and 4, so the average is 5 ÷ 3 = 1.67.

</details>

**3. Name the four conditions needed for a deadlock.**

<details>
<summary>Show answer</summary>

Mutual exclusion, hold and wait, no preemption, and circular wait. Breaking any one of them prevents deadlock.

</details>

**4. What is thrashing?**

<details>
<summary>Show answer</summary>

A state where memory is so overloaded that the OS spends most of its time moving pages between RAM and disk (page faults), so very little useful work gets done.

</details>

**5. Why might Python threads not speed up a CPU-heavy calculation?**

<details>
<summary>Show answer</summary>

Because of the GIL: only one thread can run Python code at a time in a process. Use the `multiprocessing` module or a distributed engine like Spark for CPU-heavy work.

</details>

---
⬅️ Previous: [Normalization, transactions and indexing](02_Normalization_Transactions_And_Indexing.md) · 🏠 [Group home](README.md) · ➡️ Next: [OS and DBMS in data engineering](04_OS_And_DBMS_In_Data_Engineering.md)
