# Automotive Mixed-Criticality Task Manager on QNX 8.0

> **Brakes never wait, even when the car's infotainment goes rogue.**
> A real-time mixed-criticality system for a Raspberry Pi 4 running QNX Neutrino 8.0, built at the **QNX India Hackathon 2026 (Cohort 02, Cluster Level)**. **Result: Runner-Up.**

A modern car computer runs safety jobs (ABS brakes, airbag) and comfort jobs (music, navigation, UI) on the same silicon. If a comfort job goes wild and eats the CPU, the safety jobs must not feel it, and the comfort jobs that are behaving must not starve either. This project shows how to get both on QNX, using only what QNX 8.0 gives us: core pinning, fixed-priority scheduling, message passing and a user-space task manager.

![Live dashboard during a decoder storm: Task Manager in PROTECT, decoder demoted 15 to 2, panel LEDs going red then yellow](docs/images/dashboard_protect.png)

*Live dashboard on the Pi during a decoder storm. Core 1 (abs, airbag) is untouched, core 2 is saturated, and the Task Manager has demoted the decoder from priority 15 to 2.*

---

## Table of contents

1. [The idea in one minute](#1-the-idea-in-one-minute)
2. [Architecture](#2-architecture)
3. [The Task Manager policy](#3-the-task-manager-policy)
4. [Message protocol (IPC)](#4-message-protocol-ipc)
5. [The actors](#5-the-actors)
6. [Tools: panel, dashboard, scripts](#6-tools-panel-dashboard-scripts)
7. [Repository layout](#7-repository-layout)
8. [Build, deploy and run](#8-build-deploy-and-run)
9. [Evidence: what we saw](#9-evidence-what-we-saw)
10. [How we got here: experiments to final design](#10-how-we-got-here-experiments-to-final-design)
11. [Bugs we hit and how we fixed them](#11-bugs-we-hit-and-how-we-fixed-them)
12. [Limitations and honest framing](#12-limitations-and-honest-framing)
13. [Future work](#13-future-work)
14. [Troubleshooting](#14-troubleshooting)
15. [Team](#15-team)

---

## 1. The idea in one minute

| Problem | Our answer |
|---|---|
| A runaway comfort job can starve everything else on its core. | A **Task Manager (TM)** measures every comfort job's CPU share every 100 ms and **demotes** any job that stays over its budget. |
| QNX 8.0 has **no adaptive partitioning** (no CPU budgets in the kernel). | We enforce budgets ourselves by changing priorities with `SchedSet()`. |
| Safety jobs must never depend on a manager that could crash. | ABS and Airbag are pinned to **their own core**, run at the **highest priorities**, and **never send a message to the TM**. A dead TM cannot block them. |
| The TM itself can die. | A **guardian** restarts it. Comfort jobs re-register on their next report. Safety jobs never notice. |
| Judges need to see it work. | A live **dashboard** (core map, priorities, CPU use, TM events), a **3-LED panel** (green / yellow / red) and a **keyboard control** to stress either comfort job on demand. |

What the Task Manager does and does not do:

- It does **not** keep the brakes on time. Priority and a private core do that.
- It **does** keep the rest of the car usable: the greedy job is throttled, and the well-behaved jobs get their CPU back.

---

## 2. Architecture

### 2.1 Core map

```
 CORE 0            CORE 1                 CORE 2                      CORE 3
 "manager"         "safety island"        "comfort pool"              "viewers"
 ┌────────────┐    ┌──────────────────┐   ┌────────────────────────┐  ┌──────────────────┐
 │ taskmgr    │    │ abs      FIFO 63 │   │ decoder  RR 15  (40%)  │  │ panel     RR 10  │
 │ FIFO 50    │    │ airbag   FIFO 62 │   │ nav      RR 12  (30%)  │  │ dashboard RR 10  │
 │ 100 ms tick│    │ not managed      │   │ ui       RR 10  (20%)  │  │ (view only)      │
 └────────────┘    └──────────────────┘   └────────────────────────┘  └──────────────────┘
        ▲                   │                   ▲   │ register / report                │
        │  TM_QUERY_STATE   │ never messages    │   ▼ (MsgSend, 200 ms timeout)        │
        └───────────────────┼───────────────────┴─ taskmgr ◄─────────────────────────┘
                            ▼
              guardian (shell loop) restarts taskmgr if it dies, logs the restart time
```

### 2.2 Priority and core table

| Program | Core | Policy / priority | Period | Managed by TM? | Budget |
|---|---|---|---|---|---|
| `taskmgr` | 0 | FIFO 50 | 100 ms tick | (is the TM) | n/a |
| `abs` | 1 | FIFO **63** | 5 ms | **No** | n/a |
| `airbag` | 1 | FIFO **62** | 10 ms (1 ms work) | **No** | n/a |
| `decoder` (music) | 2 | RR 15 | 100 ms | Yes, `INFOTAINMENT` | 40% of one core |
| `nav` | 2 | RR 12 | 100 ms (20 ms work) | Yes, `INFOTAINMENT` | 30% |
| `ui` | 2 | RR 10 | 100 ms (10 ms work) | Yes, `INFOTAINMENT` | 20% |
| `panel` | 3 | RR 10 | 20 ms | Viewer | n/a |
| `dashboard.py` | 3 | RR 10 | 1 s refresh | Viewer | n/a |

The core plan lives in one place, `common/actors.h` (`RMASK_TM 0x1`, `RMASK_SAFETY 0x2`, `RMASK_POOL 0x4`, `RMASK_VIEW 0x8`). Actors never type raw masks.

### 2.3 Why it is built this way

| Decision | Reason |
|---|---|
| Safety jobs on a **dedicated core** | A bug on the comfort core cannot take brake CPU time. Priority alone protects only if nothing at or above 62/63 shares the core. |
| Safety jobs **never `MsgSend` to the TM** | `MsgSend` blocks until the receiver replies. If the TM died or hung, a brake loop that messaged it would freeze. ABS only waits on its own kernel timer pulse. |
| **No `printf` inside the ABS/Airbag loops** | I/O is slow and non-deterministic. Results print once, after the loop. |
| Budgets enforced by **priority demotion**, not killing | QNX 8.0 has no adaptive partitioning. Killing a job loses a car function; demoting to priority 2 only slows it. |
| **Demote after 3 over-budget ticks, restore after calm ticks** | Avoids reacting to one busy moment (a single 100 ms spike) and avoids flip-flopping. |
| **One restore per tick**, highest-priority job first | Avoids restoring everyone at once and causing a second storm. |
| **Strikes**: repeat offenders wait longer | The calm time before a restore is `5 ticks × strikes` (max 8). A job that keeps misbehaving earns a longer penalty. It is forgiven after 50 calm ticks. |
| **Absolute timers + pulses** for every periodic actor | Relative sleeps drift (see the Day-1 experiment in §10). Absolute timers beat at `t0 + k × period`. |
| `ChannelCreate(_NTO_CHF_FIXED_PRIORITY)` in actors | Without it, the receiving thread's priority follows the incoming pulse's priority, which silently undid the demotion. With it, a demoted actor stays demoted. |
| TM **idle-thread CPU measurement** per core | Gives true per-core load (100 − idle%), including processes the TM does not manage (hogs, tools). |
| Priority **inheritance** from clients | The QNX message-passing model lets a server run at its client's priority while serving it. Used by the `rpi_gpio` resource manager when the panel writes LEDs. |

---

## 3. The Task Manager policy

The TM runs a 100 ms periodic tick (kernel timer → pulse → `MsgReceive` loop). Each tick it:

1. **Samples every core's load** from the idle thread of each CPU (`ClockId(1, cpu+1)` + `ClockTime`).
2. **Samples every registered job's share of one core** with `ClockId(pid, tid)` + `ClockTime`, divided by the *real* elapsed time (not the nominal 100 ms).
3. **Counts** consecutive over-budget ticks (`over`) and calm ticks (`under`) per job.
4. **Applies the policy**: demote, restore (one per tick), update the system state.
5. **Raises a safety alarm** if the safety core goes over 50% load (event only, it never touches safety jobs).

### 3.1 Tunables (all in `common/taskmgr.c`)

| Constant | Value | Meaning |
|---|---|---|
| `TICK_NS` | 100 ms | monitor period |
| `OVER_TICKS` | 3 | over-budget ticks in a row before demotion |
| `DEMOTE_PRIO` | 2 | priority given to a demoted job (policy `SCHED_RR`) |
| `CALM_TICKS` | 5 | base calm ticks before a restore (multiplied by strikes) |
| `MAX_STRIKES` / `FORGIVE_TICKS` | 8 / 50 | penalty cap / calm time that clears the penalty |
| `POOL_HOT_PCT` / `HOT_TICKS` | 90% / 2 | pool load that means PRESSURE |
| `POOL_CALM_PCT` | 70% | pool load below which the pool counts as calm |
| `SAFETY_CORE` / `SAFETY_ALARM_PCT` | 1 / 50% | safety-core alarm threshold |
| `POOL_FIRST` / `POOL_LAST` | 2 / 2 | which cores count as the comfort pool |
| `TM_PRIO` / `TM_CORE_MASK` | 50 / 0x1 | TM scheduling |

All thresholds are starting values; tune them against the real workload.

### 3.2 States

```mermaid
stateDiagram-v2
    [*] --> NORMAL
    NORMAL --> PRESSURE: pool load >= 90% for 2 ticks
    PRESSURE --> NORMAL: pool load drops
    NORMAL --> PROTECT: a job is demoted
    PRESSURE --> PROTECT: a job is demoted
    PROTECT --> RECOVER: pool load < 70% for 5 ticks
    RECOVER --> PROTECT: pool gets hot again
    RECOVER --> NORMAL: all jobs restored
```

| State | Meaning | LED (panel) |
|---|---|---|
| NORMAL | everyone within budget | green |
| PRESSURE | pool is hot but nobody is over budget long enough yet | green |
| PROTECT | at least one job is demoted | yellow |
| RECOVER | demoted jobs exist but the pool is calm; restores happening one per tick | yellow, then green |

### 3.3 Demote and restore, step by step

```
tick N    decoder share 99% > budget 40%      over = 1
tick N+1  decoder share 99%                   over = 2
tick N+2  decoder share 99%                   over = 3  → SchedSet(pid, tid, SCHED_RR, 2)   [DEMOTE 15 → 2]
          nav (12) and ui (10) now outrank the decoder and run first
...       decoder stops storming (or core 2 becomes calm)
tick M..  under >= 5 × strikes, or pool_calm >= 5 × strikes
          → SchedSet(pid, tid, saved_policy, base_prio)   [RESTORE 2 → 15]   (one job per tick)
```

The TM stores the job's original policy and priority at demotion time, so the restore puts back exactly what it took. On shutdown (SIGTERM/SIGINT) the TM **restores every demoted job** before exiting.

### 3.4 Watch-only mode (`--off`)

`taskmgr --off` still monitors and reports, but never changes a priority. This gives a fair **"without Task Manager"** baseline for the comparison in §9.

---

## 4. Message protocol (IPC)

The contract is `common/tm_proto.h`. It was agreed by all three of us on day one and then frozen. Every message starts with a 16-bit type.

| Message | Direction | Payload (summary) | Reply |
|---|---|---|---|
| `TM_REGISTER` | actor → TM | name, class, tid, base priority, budget %, period, deadline | `handle` (slot index) |
| `TM_REPORT_LOAD` | actor → TM | handle, deadline-miss count | empty |
| `TM_REQUEST` | client → TM | req id, op (`PLAY_SONG`), max time (ms), work (ms) | done, or `ETIMEDOUT` / `EINVAL` |
| `TM_QUERY_STATE` | viewer → TM | none | full snapshot: state, per-core load, pool load, every job (share, budget, priorities, demote count, misses), last 16 events |

Pulses used by the TM: `PULSE_MONITOR_TICK` (100 ms tick) and `PULSE_REQ_TIMER` (request deadlines).

Task classes: `CRITICAL 0`, `SAFETY 1`, `ASSIST 2`, `INFOTAINMENT 3`, `BACKGROUND 4`. Only classes `>= ASSIST` with a budget `> 0` are ever managed.

Robustness rules we followed everywhere:

- The **pid is taken from the kernel** (`_msg_info.pid`), never from the message, so an actor cannot register someone else.
- **Every received message gets exactly one reply** (`MsgReply` or `MsgError`). A missing reply leaves the client stuck in `REPLY` state.
- Messages are **length-checked** (`info->msglen`) before use.
- Every QNX call's return value is checked; `pthread_*` calls are checked as error numbers, not `-1`.
- Actor → TM calls use a **200 ms `TimerTimeout`**, so a stuck TM cannot hang a comfort job. If the TM is gone, `tm_link_report()` retries registration on its next report.
- `--off`, `-q` (quiet) and a clean `SIGTERM` path in the TM.

---

## 5. The actors

All actors share `common/actors.c` / `actors.h`: pin to a core and set a priority (`actor_setup`), start an absolute-time periodic timer that delivers a pulse (`actor_timer_start`), wait for it and measure **lateness** (`actor_wait_tick`), collect min/avg/max/misses (`lat_*`), and burn CPU for a given time (`actor_spin_ns`). Each actor prints one timing summary when it exits.

| Actor | Role | Notes |
|---|---|---|
| `abs` | ABS brake loop, **FIFO 63, 5 ms** | Records how late each wake-up is. A miss is a wake-up later than **1 ms**. No `printf` in the loop, never contacts the TM. |
| `airbag` | Airbag monitor, **FIFO 62, 10 ms, 1 ms work** | Shares core 1 with ABS (ABS always preempts it). Not registered with the TM, so the TM cannot demote it. Workload/timing demonstration only, not a real airbag controller. |
| `decoder` | Music decoder, **RR 15**, 40% budget | Modes: `light` (20 ms per 100 ms frame ≈ 20%), `busy` (100%), `burst` (10 s busy / 10 s light, shows demote **and** restore). `SIGUSR1` toggles **storm**. The "villain" of the demo. |
| `nav` | Navigation, **RR 12**, 30% budget | The **victim**: when the decoder storms at 15, nav (12) cannot run and its frames start late. After the demotion it runs on time again. |
| `ui` | UI, **RR 10**, 20% budget | Lowest comfort priority. `SIGUSR1` toggles stress: it burns the remainder of every frame. |

The header comment of each source file lists its arguments and how to run it. `decoder` takes `[light|busy|burst] [name]`, and `abs` and `airbag` take an optional cycle count (`0` = run until stopped).

---

## 6. Tools: panel, dashboard, scripts

### 6.1 `panel` (hardware LEDs + stress control)

Runs on core 3 (RR 10). Polls the TM every 100 ms (50 ms limit) and drives three LEDs through the `rpi_gpio` resource manager.

| LED | GPIO | Lit when |
|---|---|---|
| Green | 17 | all registered jobs are within budget |
| Yellow | 27 | at least one job is **demoted** |
| Red | 22 | a registered job is over budget and **not yet demoted** (held for 1 s so it is visible) |
| (all off) | | the TM is offline |

Keyboard (run it in the foreground on a real terminal):

| Key | Action |
|---|---|
| `1` | select **decoder** as the stress target |
| `2` | select **ui** as the stress target |
| `s` | toggle stress on the selected target (`SIGUSR1`) |
| `q` | quit (stress is cleared on exit) |

Safety rules: the panel validates the target pid, handles missing or terminated processes, and **can never stress ABS or Airbag**.

Wiring (Pi powered off; 330 Ω series resistor on each LED, LED cathode to GND):

| LED | GPIO (BCM) | Physical pin |
|---|---|---|
| Green | 17 | 11 |
| Yellow | 27 | 13 |
| Red | 22 | 15 |
| GND | n/a | 9 / 14 / 20 |

> Early versions used a physical push button to trigger the critical state. We replaced it with the keyboard `s` key so a judge can pick **which** actor to stress.

### 6.2 `dashboard.py` (live core map)

Run on the Pi (core 3, as root so it can read every thread's runmask). It combines `pidin` (core, policy, priority, state, CPU time per thread), the TM's output log (state, events) and a small CPU-hog reader into one screen:

- **Per core:** a load bar plus every program on it with PID, TID, priority, policy (FIFO/RR), state, CPU use and CPU time.
- **Banner:** TM state (NORMAL / PRESSURE / PROTECT / RECOVER), `enforcing` or `watch-only`, pool load.
- **Notes column:** `DEMOTED 15->2` and **planned vs actual priority** mismatches in colour.
- **Last TM events:** state changes, demotions, restores.

It uses an expected-plan table (which program should be on which core at which priority), so a process on the wrong core or priority is visible at a glance. `--check` prints the plan check once and exits.

### 6.3 Scripts

| Script | Where | Purpose |
|---|---|---|
| `scripts/run.ps1` | Windows laptop (PowerShell) | One command: validates the builds, stops any old run, copies binaries to `/tmp/deploy` on the Pi and **renames them into `/tmp`** (so a running binary can be replaced), then opens three windows: **SYSTEM**, **PANEL**, **DASHBOARD**. `-Off` = watch-only, `-Action stop\|status\|killtm`. |
| `scripts/demo.sh` | Raspberry Pi (as root) | `start [--off]`, `stop`, `status`, `panel`, `dash`, `killtm`, `install`. Starts all six programs, the **guardian** loop, and logs to `/tmp/run1/`. `stop` prints every actor's timing summary. |

The guardian is a shell loop that restarts `taskmgr` if it dies (it ignores SIGHUP so closing an SSH window does not kill it) and writes every restart to `guard.log`, which gives the recovery time.

---

## 7. Repository layout

```
qnx_hackathon/
├── Makefile                 # builds everything into build/ (objects in build/obj/)
├── car/                     # actors: the "car" side
│   ├── abs.c                #   FIFO 63, 5 ms, safety core
│   ├── airbag.c             #   FIFO 62, 10 ms, safety core
│   ├── decoder.c            #   RR 15, comfort, storm via SIGUSR1
│   ├── nav.c                #   RR 12, comfort (victim)
│   └── ui.c                 #   RR 10, comfort, stress via SIGUSR1
├── common/
│   ├── tm_proto.h           # the contract between TM and everyone else
│   ├── taskmgr.c            # the Task Manager
│   ├── actors.h / actors.c  # shared actor helpers + TM client link (tm_link_*)
├── tools/
│   ├── panel.c              # LEDs + keyboard stress control
│   └── dashboard.py         # live core-map dashboard
├── scripts/
│   ├── demo.sh              # runs on the Pi
│   └── run.ps1              # runs on the laptop
└── docs/images/             # screenshots used in this README
```

---

## 8. Build, deploy and run

### 8.1 Requirements

- Raspberry Pi 4 with the QNX 8.0 hackathon image, reachable at `10.0.0.1` (laptop `10.0.0.2`, direct Ethernet).
- QNX SDP 8.0 + Momentics IDE on the laptop (Windows). Load the SDK environment (`qnxsdp-env.bat`) before building from a terminal.
- SSH access as `qnxuser` (use `su` for root; root is needed for `SchedSet` on other processes and for reading every thread's runmask).
- Three LEDs wired as in §6.1 (optional; the system also runs without them).

### 8.2 Build

```bash
make            # builds taskmgr abs airbag decoder nav ui panel into build/
make clean      # removes build/
make deploy     # scp to qnxuser@10.0.0.1:/tmp/
```

Compiler: `qcc -Vgcc_ntoaarch64le -Wall -g -O2 -std=gnu11 -Icommon`.

### 8.3 One-command run from the laptop

```powershell
.\scripts\run.ps1              # enforcing mode (task manager active)
.\scripts\run.ps1 -Off         # watch-only baseline (no demotions)
.\scripts\run.ps1 -Action status
.\scripts\run.ps1 -Action killtm   # kill the TM live to show recovery
.\scripts\run.ps1 -Action stop     # stop everything and print timing summaries
```

### 8.4 Manual run on the Pi

```sh
su                                   # become root
./demo.sh start                      # or: ./demo.sh start --off
./demo.sh dash                       # in a second SSH window
./demo.sh panel                      # in a third SSH window (foreground terminal)
./demo.sh status
./demo.sh stop                       # prints every actor's timing summary
```

### 8.5 Suggested 90-second demo

| Time | What to do | What you should see |
|---|---|---|
| 0–15 s | Start in enforcing mode | All green. Core 1: abs + airbag. Core 2: decoder, nav, ui. Panel LED **green**. |
| 15–30 s | Press `s` on the panel (decoder selected) | Decoder jumps to ~100%. Core 2 load → 100%. Panel LED **red**. |
| 30–60 s | Wait | TM state → **PROTECT**; decoder shown as `DEMOTED 15->2`; panel LED **yellow**. Nav and ui keep running. |
| 60–75 s | `killtm` | Dashboard shows TM offline, LEDs go dark. ABS and Airbag are unaffected. The guardian restarts the TM (see `guard.log`). |
| 75–90 s | Press `s` again to stop the stress | Calm ticks accumulate, TM goes **RECOVER**, decoder is **restored 2 → 15**, LED **green**. |

Then press `2`, `s` to repeat the same story on the UI actor.

What the end of the demo looks like once the decoder has been restored (state NORMAL, decoder back at priority 15, `restore decoder 2 -> 15` in the event list):

![Dashboard back in NORMAL after the decoder is restored](docs/images/dashboard_normal.png)

For a deeper look, the System Profiler traces with and without the Task Manager are in [§9.2](#92-system-profiler-comparison-without-vs-with-the-task-manager).

---

## 9. Evidence: what we saw

### 9.1 Observations: live dashboard and LED panel

**Normal operation, after recovery.** Decoder restored to priority 15, pool load 51%, TM state NORMAL. The last events show `restore decoder 2 -> 15`.

![Dashboard in NORMAL state](docs/images/dashboard_normal.png)

**Under stress.** The decoder is stressed with `s`. The TM goes to **PROTECT**, the decoder is demoted `15 -> 2`, and the panel log shows the LED going **RED (greedy) → YELLOW (demoted) → GREEN (under budget)** as stress is toggled.

![Dashboard in PROTECT state](docs/images/dashboard_protect.png)

What the two screenshots show:

- **Core isolation holds.** `abs` (63) and `airbag` (62) stay on core 1 at about 12% load in both states, and the Task Manager on core 0 stays at about 1%.
- **The storm is contained to core 2.** In PROTECT, core 2 is at 100% load, but the load never leaks onto cores 0, 1 or 3.
- **The policy acts on the right job.** Only the decoder is demoted (`15 -> 2`). `nav` (12) and `ui` (10) keep their priorities and keep running.
- **Recovery is automatic.** After the stress stops, the TM logs `restore decoder 2 -> 15`, returns to NORMAL, and pool load falls back to about 51%.
- **Hardware matches software.** The panel log tracks the TM state: RED while the decoder is greedy, YELLOW once it is demoted, GREEN when it is back under budget.

### 9.2 System Profiler comparison: without vs with the Task Manager

Two 3-second QNX Momentics kernel traces taken on the Pi under the same decoder stress. In both images, **the left half is without the Task Manager (watch-only) and the right half is with it enabled.**

**CPU activity per core: without (left) vs with (right)**

![System Profiler CPU activity, without (left) and with (right) the Task Manager](docs/images/profiler_cpu_activity.png)

**Thread timeline: without (left) vs with (right)**

![System Profiler timeline, without (left) and with (right) the Task Manager](docs/images/profiler_timeline.png)

How to read the two traces:

- **CPU 1 (red)** is a steady, low band in both traces: this is ABS + Airbag. They are isolated on their own core, so the Task Manager state does not change their pattern.
- **`abs` and `airbag` rows (timeline)** are dense, regular bands in both runs. They keep their rhythm whatever the comfort jobs do.
- **CPU 2 (blue)** is the comfort core. Its load pattern differs clearly between the two traces, and the **`decoder`, `nav` and `ui` rows in the timeline** show how the three comfort jobs share that core in each case.
- **CPU 0 (green)** is the Task Manager core plus short bursts from tools (`pidin`, `python3`, `sshd` appear on the timeline); the `taskmgr` row shows its regular 100 ms tick in both traces.

### 9.3 Numbers: Day-1 practice measurements (QNX 8.0 on our Pi)

These come from the experiments that shaped the design (see §10). They are **practice-code measurements**, kept because they justify the final design choices.

**A 5 ms ABS-style loop, 2000 cycles each**

| Run | Setup | Lateness (min / avg / max) | Misses (> 1 ms) |
|---|---|---|---|
| 1 | `usleep(5 ms)` (relative sleep) | 94 µs / 1.0 s / 2.0 s | 1999 / 2000 (drifts) |
| 2 | `clock_nanosleep`, absolute | 369 / 370 / 375 µs | 0 |
| 3 | timer + pulse (**the style we use**) | **193 / 194 / 202 µs** | **0** |
| 4 | pulse + 1 hog at prio 10 on the same core | 963 / 964 / 975 µs | 0 |
| 5 | pulse + hog **above** ABS priority on the same core | 0.5 s / 2.8 s / 5.0 s | 1000 / 1000 |
| 6 | pulse + 4 hogs at prio 10 | 814 / 815 / 821 µs | 0 |

**Task Manager on vs off (practice build: `ui` prio 12 ≈ 20%, `music` prio 15 busy, same core)**

| | Run A (`--off`) | Run B (rules on) |
|---|---|---|
| music | ~99% at prio 15 | demoted 15→2 in about 0.3 s, then ~79% |
| ui | **0% (starved)** | **~20% (kept)** |

Burst mode showed demotion about 0.3 s after each greedy phase begins (3 ticks) and restoration about 0.5 s after it calms (5 ticks).

---

## 10. How we got here: experiments to final design

We worked in phases. Each phase ended with a test on the Pi and a git commit.

### Phase 0: Bring-up and architecture on paper
- Set up QNX SDP 8.0 + Momentics, the direct Ethernet link (Pi `10.0.0.1`, laptops `10.0.0.2`), SSH (`ssh -m hmac-sha2-256`), and qconn on port 8000.
- Split the work: **A** Task Manager, **B** actors (car side), **C** dashboard, GPIO, integration and data acquisition.
- Wrote and **froze `tm_proto.h`** together so three people could code in parallel without breaking each other.

### Phase 1: Timing experiments (why the design looks like it does)
- **`timing_spike`** measured how late a 5 ms loop wakes under different techniques (table in §9.3).
  - `usleep` drifted by 2 seconds over 2000 cycles → we use **absolute timers**.
  - Timer + pulse gave ~194 µs wake-up latency and zero misses → this became `actor_timer_*`.
  - A hog at or above the ABS priority on the same core starved it completely → **priority is the only protection**, so safety needs its own core and the top priorities.
- **`victim` / `demote`** proved that `SchedSet()` can lower and raise another process's priority, which is the whole basis of budget enforcement without adaptive partitioning.

### Phase 2: First Task Manager (practice build, single shared core)
- `taskmgr` with a registration table, a 100 ms tick, share measurement from `ClockTime`, and the demote/restore rule. `fake_client` pretended to be a car job (idle / light / busy / burst).
- **Run A vs run B** showed the benefit: with the TM off the UI was starved to 0%; with it on the UI kept ~20%.
- A written code review of that build produced the fix list that shaped the final version: safety must leave the shared core; safety must never message the TM; restore should also consider pool load; the TM must answer `TM_QUERY_STATE` so tools can see it without logging inside it.

### Phase 3: Rewrite for the hackathon
- New core plan: TM alone on core 0, safety on core 1, comfort on core 2, viewers on core 3. (Early plans used a multi-core comfort pool with mask `0xC`. On our image only single-core masks behaved reliably, so the pool became core 2 and the viewers moved to core 3.)
- Shared actor library (`actors.c`) so every actor uses the same pinning, timer and lateness code.
- Task Manager gained: per-core load from idle threads, pool-aware restore, **strikes**, one restore per tick, safety-core alarm, `TM_QUERY_STATE`, `--off`, request deadlines (`TM_REQUEST` returns `ETIMEDOUT` instead of hanging), and a clean shutdown that restores demoted jobs.
- Actors written by role: `abs`, `decoder` (with burst and storm), `nav`.

### Phase 4: Eyes and hands (integration and data acquisition)
- **GPIO**: tested the `rpi_gpio` resource manager from the shell (`echo out/on/off > /dev/gpio/N`, `cat` to read), then from C. Three-LED status panel (green / yellow / red).
- **Dashboard v1** (thread view) was not intuitive for mentors, so it was **redesigned around the core map**: which process on which core, its CPU use, state, priority, CPU time, PID, TID.
- Added keyboard control (`s` to stress) in place of the push button.
- Wrote the **demo scripts** (`demo.sh`, `run.ps1`) so one command rebuilds the whole scene.

### Phase 5: Safety and comfort expansion
- Added `airbag` (second safety actor on core 1, not managed) and `ui` (third comfort actor), and extended the panel so a judge can **choose the stress target** (decoder or UI).
- Extended the dashboard's expected plan and the Makefile/scripts to six programs.

### Phase 6: Resilience, tuning, polish
- **Guardian** loop that restarts the TM, plus a kill test showing the safety side is unaffected.
- Panel LED logic corrected so yellow means "demoted", not just "over budget".
- Code cleanup: every file now carries **functional comments only**, so the logic can be explained in a code review.
- Captured System Profiler traces with and without the Task Manager (§9.2).

---

## 11. Bugs we hit and how we fixed them

| Symptom | Cause | Fix |
|---|---|---|
| Dashboard crashed on the footer line | A raw `%` inside a Python `%`-format string | Escaped as `%%` |
| Dashboard ignored core assignments | Assumed `pidin` printed runmask inline; it prints a separate `Runmask :` line | Parser rewritten for the extra line |
| Old dashboard kept running on the Pi | A stale file with the same name | Copy to a new filename or overwrite and verify with `grep` |
| Pool CPU jumped 100% ↔ 21% in a loop | Two decoders were fighting with the storm toggle and a shared pool core | Single decoder on core 2; stress is now a deliberate toggle |
| CPU share did not fall after demotion | No other job competed with the decoder on core 2, so it still used the idle time | Expected behaviour (demotion only matters when someone else needs the core). The `nav` actor exists to make this visible |
| Demotion silently undone | A timer pulse at the actor's own priority re-raised the receiver | `ChannelCreate(_NTO_CHF_FIXED_PRIORITY)` in `actors.c` |
| LED never turned yellow | TM was in `--off` (watch-only), so nothing was ever demoted | Documented; yellow requires enforcing mode |
| `scp` of `taskmgr` failed (permission denied) | The binary was running | Copy to `/tmp/deploy`, then `mv -f` into place; stop all copies first |
| `panel.c` compile errors | Missing `#include "tm_proto.h"` | Include added |
| `make`: no rule for `tools/status_panel.c` | Makefile pointed at files that were superseded | Makefile rewritten to the final file list |
| TM crashed and had to be restarted by hand | No supervisor | Guardian loop in `demo.sh` |
| `airbag` miss limit (1 ms) is tight, `ui` may show misses in normal mode | Real wake-up latency sits close to the limits | Kept as is (not detrimental to the demo); raise `AIRBAG_MISS` to 2 ms or `UI_MISS` to 50 ms if a real run needs it |

---

## 12. Limitations and honest framing

- The Task Manager **does not make the brakes meet deadlines**. Priority and core isolation do. The TM keeps the rest of the car usable and prevents anything from waiting forever.
- Enforcement is **reactive**: a job can monopolise its core for about 3 ticks (≈ 300 ms) before it is demoted.
- A demoted job still uses idle CPU. Demotion matters when another job needs the core, which is the correct behaviour but means the **CPU-share number alone does not drop** if nobody else is competing.
- Budgets are **percentages of one core** and are measured from per-thread CPU time; they are not a kernel guarantee. QNX 8.0 has no adaptive partitioning.
- `abs` and `airbag` are **timing/workload demonstrations**, not real controllers.
- The TM runs as **root** for `SchedSet`. Hardening (a separate user for safety jobs, dropping abilities with `procmgr_ability`) is future work.
- A TM that is alive but hung is not detected by the guardian (only a crash is).
- The Day-1 numbers in §9.3 come from the practice code that led to this design, not from the final build. Each final actor prints its own lateness summary when stopped (`./demo.sh stop`).

---

## 13. Future work

- **Heartbeat** from the TM to the guardian so a hung (not dead) TM is also restarted. QNX's High Availability Manager is the production-grade alternative.
- **Drop privileges**: run safety jobs as another user and remove `PROCMGR_AID_SCHEDULE` from everything except the TM, so the OS itself refuses `SchedSet` on brakes.
- **Interrupt-driven** safety inputs (`InterruptAttachThread`) instead of polling, for button/edge events.
- **Faster reaction**: shorten the demote threshold, or demote proportionally rather than a fixed priority 2.
- **QNX Adaptive Partitioning** (or a hypervisor / separate ECU) on later QNX versions for hard CPU guarantees.
- **TimerTimeout** on every client request so deadlines are enforced by the kernel itself.
- Log to CSV from a separate logger (the TM already exposes everything through `TM_QUERY_STATE`) for charts of run A vs run B.
- Add more actors (steering, camera post-processing, OTA update at the lowest priority) using the same registration contract.

---

## 14. Troubleshooting

| Symptom | Likely cause | Check / fix |
|---|---|---|
| A program hangs | A message was never replied to | `pidin -p <pid>`: state `REPLY` means a missing reply |
| `name_open: ENOENT` | `taskmgr` not running | Start it first; `ls /dev/name/local` |
| `name_attach: EEXIST/EBUSY` | A second `taskmgr` is running | `slay taskmgr` (also stop teammates' copies) |
| `SchedSet` / priority: `EPERM` | Not root | `su` |
| `SchedSet`: `ESRCH` | The thread exited | Normal; the TM removes it |
| Pinning ignored | Runmask set on another thread | Each actor pins itself (`actor_setup`) |
| Core numbers wrong in the dashboard | Not root, so `pidin` cannot read the runmask of root's processes | Run the dashboard as root |
| Panel says "key mode needs a terminal" | Started with `&` or output redirected | Run it in the foreground |
| LED never goes yellow | TM in `--off` mode | Restart without `--off` |
| `scp` permission denied | Binary is running | Use `run.ps1` (stage + rename) or `./demo.sh stop` first |
| `qcc` not found | SDK environment not loaded | Run `qnxsdp-env.bat` |
| `ssh` fails on Windows | MAC algorithm | `ssh -m hmac-sha2-256 qnxuser@10.0.0.1` |
| Pi freezes for seconds | A hog at priority ≥ 63 on the shell's core | Give hogs an end time; keep them off core 1 |

---

## 15. Team

| Role | Member |
|---|---|
| A: Task Manager | Abhinav Kukalakunta |
| B: Actors (car side) | Anirudh Kaushik |
| C: Dashboard, integration, data acquisition | Mohammed Aumer Ali Khan |

**Result:** 🥈 Runner-Up, QNX Hackathon 2026, Cluster Level.
