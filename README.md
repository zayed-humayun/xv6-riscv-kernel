# xv6-riscv-kernel

[xv6](https://github.com/mit-pdos/xv6-riscv) is MIT's small teaching operating system for multiprocessor RISC-V. This project extends its kernel in three ways:

| # | Addition | In short |
|---|---|---|
| 1 | **System calls** | Count system calls per process, deliver periodic alarms to a user-level handler, and report a child's run and wait times. |
| 2 | **Scheduling algorithms** | A lottery-based scheduler (LBS) and a multilevel feedback queue (MLFQ), selectable at build time next to the stock round-robin. |
| 3 | **Copy-on-write fork** | `fork` shares pages between parent and child and copies a page only when one of them writes to it. |

The project is built on the 2022 version of xv6-riscv, and everything below describes what it adds to that base. All sources are under `src/`.

## 1. System calls

Six system calls were added (numbers 22 to 27 in `kernel/syscall.h`):

| No. | Call | What it does |
|---|---|---|
| 22 | `int waitx(int *status, int *wtime, int *rtime)` | `wait`, plus the child's wait time and run time in ticks. |
| 23 | `int getSysCount(int num)` | How many times the caller's exited children, and their descendants, made system call number `num`. |
| 24 | `int sigalarm(int ticks, void (*handler)(void))` | Call `handler` every `ticks` timer ticks. |
| 25 | `int sigreturn(void)` | Return from an alarm handler to the interrupted code. |
| 26 | `int settickets(int n)` | Set the caller's number of lottery tickets (used by LBS). |
| 27 | `int get_page_faults(void)` | Number of page faults the caller has taken (used to observe copy-on-write). |

**Counting system calls.** `syscall()` in `kernel/syscall.c` increments a per-process counter for the call number before dispatching it. When a process exits, it adds its own counts, and those it inherited from its children, to its parent. A parent therefore sees the totals for a whole process subtree once that subtree has exited. The user program `syscount <mask> <command>` runs a command in a child and prints the count for one call, selected by `mask = 1 << number`:

```
$ syscount 32768 grep hello README
PID 4 called open 1 times.
```

Here 32768 is `1 << 15`, and 15 is the number of `open`.

**Alarms.** After `sigalarm(n, handler)`, the kernel counts the timer ticks that interrupt the process while it runs in user mode. On the n-th tick it saves the process's trapframe (all user registers and the program counter) and redirects the program counter to `handler`. The handler ends by calling `sigreturn()`, which restores the saved trapframe, so the interrupted code continues with every register intact. That includes `a0`, which a system call's return value would normally overwrite. The alarm is held off while the handler runs, so a slow handler is not re-entered.

**Run and wait times.** Each process records its creation time, its exit time, and the number of ticks during which it was running (`update_time()` in `kernel/proc.c`, called from the clock interrupt). `waitx` returns the run time and a wait time computed as `(exit − creation) − run`, so the wait time includes time spent asleep as well as time spent runnable.

## 2. Scheduling algorithms

The scheduler is chosen at compile time. `make qemu SCHEDULER=RR|LBS|MLFQ` passes the name as a preprocessor macro, and `scheduler()` in `kernel/proc.c` compiles the matching variant. Under all three policies a timer tick preempts the running process, as in stock xv6, so each policy makes a new decision at least once per tick.

### Round robin (`RR`, the default)

The stock xv6 scheduler, unchanged.

### Lottery-based scheduling (`LBS`)

- Each process holds tickets: one by default, changed with `settickets(n)`, and inherited by children at `fork`.
- At each decision the scheduler adds up the tickets of all runnable processes, draws a number below that total (a linear congruential generator in `kernel/rand.h`), and walks the runnable processes to find the holder of the winning ticket.
- Tie-break: if other runnable processes hold the same number of tickets as the winner, the one created earliest runs instead.

A process with more tickets is therefore proportionally more likely to be chosen, and processes with equal tickets run in arrival order. With the default of one ticket each, the tie-break settles every draw and the policy behaves like first-come-first-served. Arrival times are measured in ticks, so processes created within the same tick are not ordered by this rule.

### Multilevel feedback queue (`MLFQ`)

- Four priority levels, 0 (highest) to 3, with time slices of 1, 4, 8 and 16 ticks.
- A new process starts at level 0.
- The scheduler always runs a runnable process from the highest non-empty level. Because the choice is repeated every tick, a process that becomes runnable at a higher level preempts one at levels 0 to 2 within a tick.
- Each process accumulates the ticks it has used at its current level. When the total reaches that level's slice, the process drops one level and the count restarts. The count is kept when the process sleeps, so giving up the CPU just before the slice ends does not preserve its priority.
- Level 3 is served round-robin, 16 ticks per process per round.
- Priority boost: whenever the tick count is a multiple of 48, every runnable process returns to level 0, which prevents starvation of long-running processes.

There are no separate queue structures. Each process stores its level, and the scheduler scans the process table once per level; levels 0 to 2 pick the first runnable process in table order. `Ctrl-P` prints each process's level and the ticks it has used there.

### Measurements

`schedulertest` starts five children that all do the same amount of computation. Two of them sleep for a tick between short bursts, like interactive programs, and three only compute. The parent collects each child's times with `waitx` and prints the averages. Over three runs per configuration (in ticks; one tick is about 0.1 s):

| Scheduler | 1 CPU: average run / wait | 3 CPUs: average run / wait |
|---|---|---|
| RR | 13–14 / 79–80 | 9–11 / 43–44 |
| LBS | 13 / 80–83 | 6–7 / 47–49 |
| MLFQ | 19 / 78–79 | 7–8 / 45–46 |

The averages hide the main difference between the policies. Printing each child's times separately (a one-line change to a copy of `schedulertest`; one CPU, two runs) gives these turnaround times:

| Scheduler | Sleeping children | Compute-only children |
|---|---|---|
| RR | 140–141 | 58–73 |
| LBS | 144–153 | 51–66 |
| MLFQ | 106 | 81–97 |

Each sleeping child sleeps 100 times, so 100 ticks is its lower bound. Under MLFQ these children keep a high priority, run as soon as they wake, and finish in 106 ticks. Under RR and LBS they wait behind the compute-only children and take 140 to 153. The compute-only children finish later under MLFQ in exchange.

Run time is sampled once per tick: the tick is charged to whichever process is running at that instant. The sleeping children's bursts are shorter than a tick, so they are charged almost nothing and their work shows up in the compute-only children's run time. That is why the average run time differs between policies although the total work is the same.

These numbers come from QEMU's software emulation on a 4-core host, so the absolute tick counts depend on the host's speed.

## 3. Copy-on-write fork

Stock xv6 copies every page of the parent at `fork`. Here the copy is deferred:

- **Sharing at fork** (`uvmcopy` in `kernel/vm.c`). The child's page table maps the parent's physical pages. In both page tables the write permission is cleared and a `PTE_COW` flag is set; the flag uses bit 8, one of the page-table-entry bits RISC-V reserves for software.
- **Reference counts** (`kernel/kalloc.c`). The allocator keeps one counter per physical page, protected by its lock. `kalloc` sets it to 1, `fork` increments it through `inc_ref`, and `kfree` decrements it and returns the page to the free list only when it reaches 0.
- **Copy on a write fault** (`page_fault_handler` in `kernel/vm.c`, called from `usertrap` in `kernel/trap.c`). On a page fault at an address that maps a copy-on-write page, the kernel allocates a page, copies the contents, installs it as a writable private mapping, and drops one reference to the shared page. Any other page fault kills the process, as before.
- **Kernel writes to user memory** (`copyout` in `kernel/vm.c`). The kernel writes to user buffers through physical addresses and would never fault, so `copyout` checks the destination page and runs the same handler first. A `read()` into a shared buffer in the child therefore does not change the parent's copy.
- **Fault counter.** Each process counts its page faults, and `get_page_faults()` returns the count.

`fork_test` uses the counter to show the cost of each pattern after a `fork` of a process holding an 8-page buffer:

| What the child does | Extra page faults in the child |
|---|---|
| Reads all 8 pages | 0 |
| Writes to 3 of the 8 pages | 3 |
| Writes to all 8 pages | 8 |

`lazytest` checks correctness. Among other things it forks a process that holds two thirds of physical memory, which stock xv6 cannot do because there is not enough memory left for the copy.

## Building and running

You need a RISC-V GCC toolchain, QEMU with `qemu-system-riscv64`, `make`, `perl`, and a host C compiler. On Ubuntu (including WSL on Windows):

```bash
sudo apt-get install make gcc perl gcc-riscv64-linux-gnu qemu-system-misc
```

Build and boot with the default round-robin scheduler on 3 CPUs:

```bash
cd src
make qemu
```

To use another scheduler, clean first, because `make` does not notice that the option changed:

```bash
make clean
make qemu SCHEDULER=MLFQ CPUS=1
```

`SCHEDULER` is `RR`, `LBS` or `MLFQ`; `CPUS` sets the number of emulated CPUs (default 3). To leave QEMU, press `Ctrl-A`, then `X`.

The build and all results in this README were checked on Ubuntu 24.04 with GCC 13.3 (`riscv64-linux-gnu-gcc`) and QEMU 8.2.2.

## Tests

Run these from the xv6 shell:

| Command | What it checks | Result |
|---|---|---|
| `syscount <mask> <command>` | System-call counting | Prints the count, as shown above |
| `alarmtest` | `sigalarm` and `sigreturn`: the handler fires, fires repeatedly, registers are restored, the handler is not re-entered, `a0` is preserved | `test0` to `test3` pass |
| `schedulertest` | Starts 5 children (2 that sleep between bursts of work, 3 that only compute) and prints their average run and wait times from `waitx` | See Measurements |
| `lazytest` | Copy-on-write correctness and that copied pages are freed | `ALL COW TESTS PASSED` |
| `fork_test` | Page-fault counts for read-only, partial-write and full-write children | See the table in section 3 |
| `usertests` | The xv6 regression suite, with `textwrite` disabled | `ALL TESTS PASSED` under RR, LBS and MLFQ on 3 CPUs |

## Credits

xv6 is written by Frans Kaashoek, Robert Morris and Russ Cox at MIT and is distributed under the MIT license (`src/LICENSE`; the original xv6 notes are in `src/README`). The test programs `lazytest.c` and `alarmtest.c` come from MIT's xv6 labs, where they are called `cowtest` and `alarmtest`.