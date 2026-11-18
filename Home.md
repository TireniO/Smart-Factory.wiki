# Smart Factory Wiki

> **Energy-aware, decentralised scheduling of 3D printers using collective learning (I-EPOS)**
>
> MEng group project · School of Computer Science, University of Leeds · 2026/27

---

## About the project

We are building a small smart factory of 3D printers. Print jobs can be split into parts and printed in parallel on different printers. The project has three main steps:

1. **Measure** how much energy each printer uses during a print
2. **Predict** the energy of a print before it starts
3. **Schedule** print jobs with I-EPOS, a decentralised optimisation method, so the lab uses less energy and avoids power peaks

---

## Current status (Week 8)

| Area | Status |
|---|---|
| Current focus | Data collection, EDA and dashboard, failure detection research, job shop scheduling papers, Raspberry Pi setup |
| Printer data: K2 Plus and K1 (Moonraker) | Working, logger hosted on each printer |
| Printer data: Prusa SL1S (PrusaLink) | Working, logger hosted on the K2 Plus |
| Power data (Shelly Plus plug) | Working on the K2 Plus; plugs for K1, SL1S and CW1S on order |
| Raspberry Pi server | Planned: will run all loggers and later control the printers |
| Next lab session | 19 November 2026 |
| Next supervisor meeting | 24 November 2026 |

---

## Latest

| Type | Page | Summary |
|---|---|---|
| Meeting | [[Meeting 2026_11_18]] | Plugs ordered, Raspberry Pi, failure detection (FDM and resin), novelty check, EDA, job shop scheduling papers |
| Lab session | [[Lab Log 2026_11_13]] | SL1S logger hosted on the K2 Plus, first resin print, 2 K1 prints, logger fixes |
| Meeting | [[Meeting 2026_11_10]] | Held as a lab session: logger hosted on the K1, data collection |
| Documentation | [[Printer Setup and Data Collection]] | Everything about the printers, loggers, Shelly plugs and data so far |

---

## Project tasks

| Task | Name | Status |
|---|---|---|
| T1 | Hardware familiarisation | Nearly done (waiting on plugs) |
| T2 | Review of other hardware | In progress |
| T3 | Distributed optimisation / I-EPOS | In progress (reading job shop scheduling papers) |
| T4 | Distributed 3D models | Not started |
| T5 | Baseline data collection | In progress |
| T6 | Energy consumption prediction | Not started |
| T7 | Manufacturing plan generation | Not started |
| T8 | Optimisation of manufacturing process | Not started |
| T9 | Baseline vs optimised analysis | Not started |
| T10 to T14 | Report, poster, video, publication, final demo | Not started |
| T15 | Review of related work | In progress (failure detection, novelty check) |

---

## Team

| Role | Names |
|---|---|
| Students | Siddesh, Rufus, Mario, Adhiraj, Tireni, Samrath |
| Supervisors | Prof. Evangelos Pournaras, Zhuolun Li, Chuhao Qin, Srijoni Majumdar |
| Lab | Abhinav Sharma |

**Meetings:** weekly with supervisors, alternating Wednesday and Tuesday. Day-to-day questions go in the Teams chat.

---

## Wiki contents

| Page | What's in it |
|---|---|
| [[Printer Setup and Data Collection]] | How we access the printers, log printer and power data, host the scripts, and download the data |
| [[Meeting Minutes]] | All supervisor meetings, newest first |
| [[Lab Logs]] | All lab sessions, newest first |
| [[Templates]] | Templates for new minutes and lab logs |