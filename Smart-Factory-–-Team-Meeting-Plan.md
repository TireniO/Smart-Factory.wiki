# Team Meeting – 10 Dec 2026: Discussion Pointers

## 1. The goal
- One question: does printing a model in pieces across two printers (scheduled by I-EPOS) use less energy or finish faster than printing it whole on one printer?
- Every task feeds this one experiment. Failure detection stays a side feature (enters as a cost in the plans).

## 2. The steps (tentative – open to ideas)

```mermaid
flowchart TD
    Q["Does splitting a print across printers beat one printer?"]

    Q --> S2["Step 2: The numbers<br/>(we are here)"]
    Q --> S3["Step 3: I-EPOS schedule"]
    Q --> S4["Step 4: Lab prints"]
    Q --> S5["Step 5: Result"]

    S2 --> M["Mario<br/>Pick the model"]
    S2 --> R["Rufus + Mario<br/>Watts + slicer times"]
    S2 --> A["Adhiraj<br/>Resin yes or no"]
    S2 --> P["Siddesh + Adhiraj<br/>Pi energy logs"]
    S2 --> C["Plan cost<br/>Time x watts + heat"]

    S3 --> T1["Tireni + Siddesh<br/>Plans file"]
    S3 --> T2["Tireni<br/>Set the group goal"]
    S3 --> T3["Siddesh<br/>Failure cost"]
    S3 --> T4["Output<br/>Timetable + forecast"]

    S4 --> L1["Everyone<br/>One-printer baseline"]
    S4 --> L2["Everyone<br/>I-EPOS timetable"]
    S4 --> L3["Siddesh<br/>Pi logs + detector"]

    S5 --> R1["Rufus + Mario<br/>Compare script"]
    S5 --> R2["Result<br/>Energy, CO2, time"]
    S5 --> R3["Everyone<br/>Write the report"]

    style S2 stroke:#2b7de9,stroke-width:3px
    style Q fill:#e6f1fb,stroke:#2b7de9
```

1. **The question** – centralised (one printer) vs decentralised (I-EPOS across printers)
2. **The numbers** – pick the model, power per printer (heating/printing/idle), slicer time per piece. Plan cost = slicer time × printer watts + heating
3. **I-EPOS schedule** – each piece gets a few plans; I-EPOS picks one per piece → timetable + predicted energy/time
4. **Lab prints** – baseline on one printer, then the I-EPOS timetable; each run twice; Pi logs real energy and time
5. **Result** – compare energy (Wh + CO2), filament and time; check predictions vs reality

We are currently on **Step 2**.

## 3. Break tasks
- **Mario** – pick the model (2–3 candidates, short justification) by early January, then help Rufus
- **Rufus (+ Mario)** – EDA: watts per printer; slicer times per piece once the model is chosen
- **Tireni (+ Siddesh)** – I-EPOS setup: variables list, plans per piece, scenario sketch (dummy numbers first)
- **Adhiraj** – resin printer (SL1S): yes or no for this experiment, then help with the Pi
- **Siddesh** – Raspberry Pi setup, move loggers + go2rtc onto it, remote access with Abhinav; failure cost
- **Everyone** – skim ARGONAUT and the I-EPOS tutorial

## 4. Who goes first and what feeds into what

```mermaid
flowchart LR
    M["1. Mario<br/>Chosen model + its pieces"] --> R["2. Rufus + Mario<br/>Slicer time per piece"]
    E["1. Rufus<br/>EDA on existing logs:<br/>watts per printer"] --> C["3. Plan cost per piece<br/>time x watts + heating"]
    R --> C
    A["1. Adhiraj<br/>Which printers are in play"] --> T
    C --> T["4. Tireni + Siddesh<br/>I-EPOS plans → timetable"]
    F["Siddesh<br/>Failure cost"] --> T
    P["1. Siddesh + Adhiraj<br/>Pi running in lab"] --> L["5. Everyone<br/>Lab prints (baseline + I-EPOS)"]
    T --> L
    L --> X["6. Rufus + Mario<br/>Compare + report"]
```

**Can start right now (no waiting on anyone):**
- **Mario** – pick the model. Everything else depends on this, so it comes first.
- **Rufus** – EDA on the logs we already have to get watts per printer (heating, printing, idle).
- **Adhiraj** – resin yes or no, so we know which printers are in play.
- **Tireni + Siddesh** – set up I-EPOS with dummy numbers so it's ready when the real ones arrive.
- **Siddesh** – Pi setup once it arrives.

**Hand-offs:**
- Mario → Rufus: the chosen model and its pieces, so Rufus can get slicer times.
- Rufus → Tireni + Siddesh: energy and time per piece per printer (the plan costs).
- Adhiraj → Tireni + Siddesh: the list of printers to schedule on.
- Siddesh → Tireni: failure cost added to the plans.
- Tireni + Siddesh → everyone: the timetable to print in the lab.
- Pi (Siddesh) → Rufus + Mario: real energy and time logs from the lab prints for the final comparison.

**Biggest dependency:** Mario's model choice. Until it's picked, Rufus can't get slicer times and I-EPOS only has dummy numbers, so aim for early January.

## 5. Covering what Evangelos asked (8 Dec)
- Read ARGONAUT, EPOS exemplar guide, I-EPOS tutorial
- Bring concrete results (baseline Feb, I-EPOS runs Mar)
- Model printer failure in the cost of plans (Siddesh's detector → cost term)
- Sketch the optimisation scenario (Tireni + Siddesh)

## 6. Sustainability angle
- Report energy and CO2, not just Wh
- Track filament used and wasted per run
- Failed prints count as wasted energy and material

## 7. Decisions needed today
- [ ] Confirm the report deadline and page limit
- [ ] Date for the January sync call
- [ ] Everyone happy with their task?