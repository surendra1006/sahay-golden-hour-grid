# Sahay Golden-Hour Grid

**From crash to care in minutes, not confusion.**

Proof of concept for **Theme 3: Emergency Care that Saves Crash Victims** —
IIT Madras CoERS Road Safety Innovation Challenge & Hackathon 2027 (Unstop).

> **Honesty note:** this is a proof of concept. Every incident, facility,
> responder and time in this repository is **simulated sample data**. No
> real-world results are claimed anywhere in this project.

## 1. Theme and problem

**Theme 3: Emergency Care that Saves Crash Victims.**

India's crashes are getting more lethal, not just more frequent. Organizer
figures put crash severity at **36.3 deaths per 100 accidents in 2024, up
from 21.6 in 2005**. MoRTH 2024 recorded **4,87,707 accidents and 1,77,175
deaths**. A highway survey (J Family Med Prim Care, 2024) found ambulances
taking **25–35 minutes** just to reach core-highway scenes, with total
emergency access around **60+ minutes** — the entire golden hour spent
waiting, before definitive care even begins.

The failure is rarely one slow ambulance. It is a chain of delays: nobody
detects the crash, a bystander makes serial phone calls, the nearest
hospital turns out to be unable to treat the injury, and a referral hop
burns the rest of the hour. On a rural highway at night, every link in that
chain is weaker.

## 2. Solution overview

Sahay Golden-Hour Grid turns the victim's own phone into the first link:

1. **Phone-based crash detection** (simulated sensor trigger in this PoC)
   starts a **15-second cancel window**. If the victim can tap "I'm OK",
   nothing is dispatched — that window is the false-alarm guard.
2. **Simultaneous three-way dispatch**: nearest trained first responder +
   ambulance + hospital pre-alert go out at the same moment, not one phone
   call at a time.
3. **Hospital matching by capability, not just distance**:
   score = **ETA 40% + trauma capability 30% + ICU/blood readiness 20% +
   current load 10%** (lower load scores higher). Arriving 9 minutes later
   at a centre that can operate, transfuse and ventilate beats arriving
   sooner at one that must refer onward.
4. **Offline-first SMS fallback** carrying coordinates and the highway
   km-marker, so the alert leaves the phone even with no data network.
5. **Authority dashboard** with the golden-hour clock, incident timeline,
   and corridor response-gap analytics — so responders and ambulances get
   staged where the hour is actually being lost.

**Targets (not claimed results):** alert <60 seconds · responder notified
<2 minutes · hospital pre-alerted before arrival · measure the % of victims
reaching definitive care within 60 minutes.

## 3. How it works (architecture)

```
Phone sensor (simulated) ──► 15s cancel window ──► no cancel
                                                        │
              ┌─────────────────────────────────────────┼──────────────────┐
              ▼                                         ▼                  ▼
   Nearest trained responder                  Ambulance          Hospital matching
   (ETA-ranked, trained only)              (nearest ALS)    (40/30/20/10 score)
              │                                         │                  │
              └──────────────► Golden-hour clock + timeline ◄──────────────┘
                                                        │
                              No data network? ──► SMS fallback (coords + km-marker)
                                                        │
                              Authority dashboard: gap analytics by corridor stretch
```

- `index.html` — single-file, self-contained demo (no CDN, fonts or images).
  Run-demo simulation, manual controls, hospital matching table with the
  4-factor breakdown, corridor analytics, role views (Victim phone /
  Responder / Hospital / Authority), and the SMS fallback preview.
- `src/matching.py` — the same matching + dispatch logic in clean Python
  (standard library only), runnable as a demo CLI. The web demo and the
  Python engine use identical weights and sample data, so they agree.
- `data/` — simulated CSVs: hospitals, responders, sample incidents.
- `tests/test_matching.py` — standard-library `unittest` tests.

Demo scenario (simulated): rural highway stretch at night —
**NH-16, km 214, 9:42 PM**, critical severity, fictional facilities
(District Trauma Centre — Level II, City Multispeciality — Level III,
Primary Stabilisation Unit, Rural Community Hospital).

## 4. Setup and run

No installation, no dependencies, no build step.

**Web demo:** double-click `index.html` (works offline in any modern
browser), then press **▶ Run demo**. Try the manual controls too: trigger a
crash, cancel it as a false alarm, change severity, and switch role tabs.

**Python engine:**

```bash
python3 src/matching.py
```

**Tests:**

```bash
python3 -m unittest discover -s tests -v
```

Requires Python 3.8+ (standard library only).

## 5. Data or Components

All data is **simulated and labelled as such**, in the UI, in the CSV
headers, and in the code:

| File | Contents |
|---|---|
| `data/hospitals.csv` | 4 fictional facilities with ETA, trauma capability, ICU/blood readiness, load score |
| `data/responders.csv` | 4 fictional trained responders with corridor coverage |
| `data/sample_incidents.csv` | 12 invented incidents for corridor gap analytics |

Components: vanilla HTML/CSS/JS (single file), Python 3 standard library.
No external services, APIs, fonts or images.

**Indicative pilot costs (estimates, to validate):** the software layer is
near-zero marginal cost per user (phone app + SMS gateway + small cloud
backend). The real costs are operational: responder training and kits,
hospital readiness-data integration, and 24×7 dispatch oversight. A
one-corridor pilot would be dominated by training and integration effort,
not licences. These figures are planning estimates, not quotes.

## 6. Results

**What was actually tested (simulation only):**

- The matching engine ranks the fictional District Trauma Centre (Level II,
  ETA 16 min) first with **75.9**, ahead of the nearest facility, Primary
  Stabilisation Unit (ETA 7 min, **58.3**) — the intended
  capability-over-distance behaviour, verified by unit tests.
- Cancel within 15 seconds ⇒ no dispatch; untrained bystanders are never
  dispatched; score components sum to the total. All tests pass
  (`python3 -m unittest discover -s tests -v`).
- In the simulated scenario, definitive care starts at minute 43 — inside
  the golden hour. **This is a scripted simulation outcome, not evidence.**
- Corridor sample (12 simulated incidents): median 59.5 min to definitive
  care, 6/12 within 60 minutes, worst gap at km 205–225 (median 81 min) —
  illustrating the analytics method, not measuring a real corridor.

**Where it fails / open risks (honest limits):**

- **Detection is simulated.** Real crash detection needs sensor validation;
  false positives (dropped phones, potholes, hard braking) and false
  negatives (low-speed but serious crashes) are unmeasured.
- **Night, rain, rural connectivity:** GPS drift, dead zones and flat
  batteries all attack the first link. SMS fallback helps but still needs
  *some* signal.
- **Responder supply:** the grid is only as good as trained-responder
  density at 2 AM on a rural stretch; recruitment, retention and safety
  are unsolved operational problems.
- **Hospital readiness data** (ICU beds, blood, load) must be live and
  trusted; stale data makes the matching score confidently wrong.
- **Consent and privacy:** automatic location sharing after a crash needs
  clear opt-in, data-minimisation and retention rules.
- No clinical validation, no field trial, no integration with 112/108 or
  any hospital system has been done.

**Next validation steps:** sensor false-alarm study on real drives, one
corridor pilot with a highway authority, hospital readiness-feed
integration, and measuring the four target metrics on real incidents.

## 7. Demo and pitch links

- Demo video (≤2 min) and pitch deck (≤10 slides) are submitted with the
  hackathon application form.
- This repository's `index.html` is the runnable demo (double-click to open,
  or append `?autodemo=1` to auto-start the simulation).

## 8. Team

Prabhakar — product coordination & field pilot · Pradeep — application
development & integration · Surendra — data, matching logic & dashboard ·
Rutuja — research, documentation & evaluation

## Sources and credits

- IIT Madras CoERS Road Safety Innovation Challenge & Hackathon 2027
  (organizer): crash severity 36.3 deaths/100 accidents in 2024, up from
  21.6 in 2005.
- MoRTH (Ministry of Road Transport and Highways), 2024: 4,87,707
  accidents, 1,77,175 deaths.
- J Family Med Prim Care, 2024 (highway survey): ambulance 25–35 min to
  reach core-highway scenes; total emergency access ~60+ min.

**AI-assistance disclosure:** AI assistance was used to help build this
proof of concept (code, demo UI and documentation). The concept, targets
and honesty constraints are the author's; all sample data is simulated and
labelled, and no real-world performance is claimed.

## License

MIT — see `LICENSE`.
