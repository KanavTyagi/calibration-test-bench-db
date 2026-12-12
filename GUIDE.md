# Electronics Manufacturing Calibration and Test Bench Management System

**A plain-language guide to the whole project**

IENG 3316, Design of Information Management Systems (Fall 2026), three-person group project

You do not need to know anything about databases or electronics to read this guide. Technical words are explained when they first matter, and there is a [glossary](#19-glossary) at the end.

> **About the examples:** all the data is made up. Results that depend on dates are shown as they were on **November 30, 2026**. The database compares dates with today's date, so on a later day some instruments will show a different status.

---

## Contents

1. [The project in one minute](#1-the-project-in-one-minute)
2. [The problem we are solving](#2-the-problem-we-are-solving)
3. [Background: a few ideas to understand first](#3-background-a-few-ideas-to-understand-first)
4. [Who uses it](#4-who-uses-it)
5. [What it does and does not do](#5-what-it-does-and-does-not-do)
6. [How the system fits together](#6-how-the-system-fits-together)
7. [The data: eight tables](#7-the-data-eight-tables)
8. [How the tables connect](#8-how-the-tables-connect)
9. [The most important logic: can this instrument be used?](#9-the-most-important-logic-can-this-instrument-be-used)
10. [Is a test bench ready?](#10-is-a-test-bench-ready)
11. [Rules that protect the data](#11-rules-that-protect-the-data)
12. [Queries: the questions the database answers](#12-queries-the-questions-the-database-answers)
13. [Screens and reports](#13-screens-and-reports)
14. [How to open and use it](#14-how-to-open-and-use-it)
15. [A tour of the sample data](#15-a-tour-of-the-sample-data)
16. [Testing](#16-testing)
17. [How the project developed, and how AI was used](#17-how-the-project-developed-and-how-ai-was-used)
18. [Design quality and limitations](#18-design-quality-and-limitations)
19. [Glossary](#19-glossary)
20. [Files in this repository](#20-files-in-this-repository)

---

## 1. The project in one minute

An electronics factory tests its products with measuring instruments such as oscilloscopes and multimeters. This project is a **Microsoft Access database application** that keeps track of those instruments.

It answers one main question:

> **Which instruments can be used right now, and where are they?**

To answer it, the database brings together:

- **what** instruments the facility has,
- **when** each one was last calibrated and when it is due again,
- **what condition** it is in and whether it is waiting for repair,
- **which test bench** it is on, and
- **what each test bench needs** before work can start there.

The user clicks buttons on a main menu to enter information or open reports. The database works out the answers itself.

---

## 2. The problem we are solving

A technician starts setting up a test station. Partway through, they find that one required instrument is past its calibration date. They now have to hunt for a replacement, and testing waits.

This happens when information is scattered. One list says where equipment is, another holds calibration dates, and repair notes live somewhere else. Nobody can quickly tell whether a given instrument is safe to use.

The idea came from a problem one group member saw during a co-op work term.

**Why it matters, from an industrial engineering point of view:**

| Area | How the database helps |
|---|---|
| Quality management | Shows which instruments should not be trusted for measurements |
| Maintenance planning | Records faults and repairs, and lists unfinished work |
| Resource allocation | Shows which instruments are free and which are on a bench |
| Operational efficiency | Less time spent searching for equipment information |
| Production planning | Shows which test benches are ready before work is scheduled |

---

## 3. Background: a few ideas to understand first

**Instrument.** A device that measures or powers electronic circuits. The database covers seven types:

| Type | What it is used for | Tag prefix in sample data |
|---|---|---|
| Oscilloscope | Shows how an electrical signal changes over time | OSC |
| Digital Multimeter | Measures voltage, current and resistance | DMM |
| DC Power Supply | Supplies steady power to a circuit being tested | PSU |
| Function Generator | Creates test signals | FGN |
| Spectrum Analyzer | Shows which frequencies are in a signal | SPA |
| LCR Meter | Measures electronic components (inductance, capacitance, resistance) | LCR |
| Electronic Load | Draws power in a controlled way to test power sources | ELD |

**Instrument tag.** The facility's own label for one physical device, such as `DMM-001`. No two instruments can share a tag.

**Calibration.** A check that an instrument measures correctly, done against a trusted reference. Each calibration has a date, a **next due date**, and usually a result:

- **Pass:** the instrument was within limits.
- **Adjusted:** it was corrected during calibration.
- **Fail:** it did not meet requirements.

**Calibration provider.** Whoever performed the calibration: an **internal** lab or an **external** company.

**Calibration exempt.** Some instruments do not need regular calibration. They must be marked as exempt, with a written reason.

**Maintenance.** Work done on an instrument. It is either:

- **Corrective:** fixing something that is wrong.
- **Preventive:** routine care to stop problems from happening.

**Test bench.** A work station where products are tested, such as `TB-01`. Each bench can have a list of **required instruments**, for example "two power supplies and one oscilloscope".

**Assignment.** A record that an instrument is (or was) on a particular bench, with a start date and, once it leaves, a release date.

---

## 4. Who uses it

| User | Their question | Where they find the answer |
|---|---|---|
| Test technician | Can I use this instrument, and where is it? | Instrument Availability report |
| Calibration technician | What needs calibration, and when? | Calibration Due and Overdue report |
| Production supervisor | Which benches are ready? | Bench Readiness report |
| Quality control staff | Is anything on a bench that should not be used? | On a Bench but Not Usable report |
| Quality control staff | What is an instrument's calibration record? | Calibration History report |
| Maintenance technician | What is waiting for work? | Open Maintenance report |

---

## 5. What it does and does not do

**It does:**

- store instruments, calibrations, maintenance, technicians, providers, benches, bench requirements and assignments;
- calculate calibration status, whether each instrument is usable, and whether each bench is ready;
- keep history instead of overwriting it, when users add new records;
- block many kinds of incorrect data.

**It does not:**

- connect to instruments or read live measurements;
- calibrate anything or test products automatically;
- send email reminders;
- manage parts inventory, production schedules or company business systems;
- predict failures;
- have user logins or different permission levels.

These limits are deliberate. This is a database course project, not factory automation software.

---

## 6. How the system fits together

A Microsoft Access application has layers. Information flows like this:

```text
   YOU
    |   click buttons, type records
    v
 FORMS  (the screens)
    |   save data
    v
 TABLES (where facts are stored)  <--- RULES check every save
    |   are read by
    v
 QUERIES (do the calculations)
    |   feed
    v
 REPORTS (readable answers)
```

- **Tables** store facts, such as "DMM-001 was calibrated on this date".
- **Rules** stop bad facts from being saved.
- **Queries** combine facts and calculate answers.
- **Forms** make entry and lookup easy.
- **Reports** present answers in a readable layout.

**A key design choice:** answers that change over time are **never typed in or stored**. "Overdue" is not saved anywhere. The database works it out from the due date each time you look. A stored status would go out of date without anyone noticing.

---

## 7. The data: eight tables

A **table** is like one sheet of a spreadsheet. Each row is one record.

Every table has an **ID number** that identifies each row. This is its **primary key (PK)**. A **foreign key (FK)** is an ID that points to a row in another table.

Six are **main tables**. Two are **junction tables**, which connect other things together.

Fields marked * are required.

### 7.1 INSTRUMENT: one row per physical device

| Field | Meaning |
|---|---|
| InstrumentID (PK) | Internal ID number |
| InstrumentTag * | Facility label, such as `OSC-001`. Must be unique |
| InstrumentType * | One of the seven types |
| ModelNumber | Manufacturer's model |
| SerialNumber | Manufacturer's serial number |
| CalibrationExempt * | Yes or No (starts as No) |
| ExemptionReason | Must be filled in if exempt |
| InstrumentCondition * | Serviceable, Needs Repair, Quarantined or Retired |

**Condition values:** *Serviceable* means working. *Needs Repair* means faulty. *Quarantined* means set aside so it is not used. *Retired* means permanently out of service.

### 7.2 CALIBRATION: one row per calibration performed

| Field | Meaning |
|---|---|
| CalibrationID (PK) | Internal ID number |
| InstrumentID (FK) * | Which instrument |
| ProviderID (FK) * | Who performed it |
| TechnicianID (FK) * | Staff member responsible |
| CalibrationDate * | When it was done. Cannot be in the future |
| NextDueDate * | When it is due again. Cannot be before the calibration date |
| CalibrationResult | Pass, Fail, Adjusted, or blank |
| CertificateNo | Certificate reference |

### 7.3 PROVIDER: who performs calibrations

| Field | Meaning |
|---|---|
| ProviderID (PK) | Internal ID number |
| ProviderName * | Name |
| ProviderType * | Internal or External |
| ContactInfo | How to reach them |

### 7.4 MAINTENANCE: one row per job

| Field | Meaning |
|---|---|
| MaintenanceID (PK) | Internal ID number |
| InstrumentID (FK) * | Which instrument |
| TechnicianID (FK) * | Who is responsible |
| MaintenanceDate * | Date reported or started |
| MaintenanceType * | Preventive or Corrective |
| MaintenanceStatus * | Reported, In Progress or Completed |
| FailureDescription | What went wrong |
| RepairDate | When it was repaired. Cannot be before MaintenanceDate |
| Description | Work performed |

### 7.5 TECHNICIAN: staff members

| Field | Meaning |
|---|---|
| TechnicianID (PK) | Internal ID number |
| TechnicianName * | Name |
| Department | Department |
| Active * | Yes if they can take on new work |

### 7.6 BENCH: test stations

| Field | Meaning |
|---|---|
| BenchID (PK) | Internal ID number |
| BenchCode * | Label such as `TB-01`. Must be unique |
| BenchName * | Descriptive name |
| Location | Where it is |
| Active * | Yes if the bench is in use |

### 7.7 INSTRUMENT_ASSIGNMENT (junction): where instruments are and have been

| Field | Meaning |
|---|---|
| AssignmentID (PK) | Internal ID number |
| InstrumentID (FK) * | Which instrument |
| BenchID (FK) * | Which bench |
| AssignedDate * | When it went to the bench (starts as today) |
| ReleasedDate | When it left. **Blank means it is still there** |

**Why a separate table?** If the bench were simply written on the instrument, moving it would erase where it had been. With one row per stay, the history remains.

### 7.8 BENCH_REQUIREMENT (junction): what each bench needs

| Field | Meaning |
|---|---|
| BenchRequirementID (PK) | Internal ID number |
| BenchID (FK) * | Which bench |
| InstrumentType * | Which type is needed |
| RequiredQuantity * | How many. At least 1 |

A bench cannot list the same type twice. To need two power supplies, you enter one row with quantity 2.

A requirement asks for a **type**, not a specific device. Any usable instrument of that type that is assigned to the bench counts.

---

## 8. How the tables connect

Each arrow starts at the "one" side and points to the "many" side. For example, one provider can have many calibrations.

```text
 PROVIDER ----------> CALIBRATION <---------- TECHNICIAN
                           ^                       |
                           |                       |
                           |                       v
                      INSTRUMENT ----------> MAINTENANCE
                           |
                           |
                           v
                 INSTRUMENT_ASSIGNMENT <---------- BENCH ----------> BENCH_REQUIREMENT
```

The same eight links written out:

| One... | ...can have many | Example |
|---|---|---|
| Instrument | Calibrations | `DMM-001` has been calibrated several times |
| Instrument | Maintenance jobs | An instrument may be repaired more than once |
| Instrument | Assignments | It can move between benches over time |
| Provider | Calibrations | One lab calibrates many instruments |
| Technician | Calibrations | One person handles many calibrations |
| Technician | Maintenance jobs | One person handles many jobs |
| Bench | Assignments | Several instruments sit on one bench |
| Bench | Requirements | A bench needs several types of instrument |

Each link is a **one-to-many relationship**. Access enforces **referential integrity** on all of them. This means:

- you cannot create a calibration for an instrument that does not exist;
- you cannot delete an instrument, person, provider or bench while other records still refer to it;
- deletions and ID changes never spread automatically to related records.

---

## 9. The most important logic: can this instrument be used?

### 9.1 Step one: find the latest calibration

An instrument may have many calibration records. Only the **most recent one** counts. The database picks the newest calibration date. If two share a date, the one with the higher ID number (normally the one entered later) wins.

### 9.2 Step two: calibration status

Checked in this order:

| If... | Status shown |
|---|---|
| The instrument is exempt | **Exempt** |
| It has no calibration record | **Never Calibrated** |
| The next due date is before today | **Overdue** |
| It is due today or within the next 30 days | **Due Soon** |
| Otherwise | **Current** |

An instrument that is due **today** is still in date. It becomes overdue tomorrow.

> **"Current" does not mean "usable".** This status only describes dates. A broken or failed instrument can still show "Current".

### 9.3 Step three: is it usable?

An instrument is usable only if it passes **all four** checks:

```text
 1. Is its condition "Serviceable"?                      no --> NOT USABLE
        | yes
 2. Is its latest calibration result something
    other than "Fail"?                                   no --> NOT USABLE
        | yes
 3. Is there NO unfinished corrective maintenance?       no --> NOT USABLE
        | yes
 4. Is it exempt, OR is its next due date
    today or later?                                      no --> NOT USABLE
        | yes
      USABLE
```

Details worth knowing:

- Being **exempt** only skips the date check (check 4). A failed result, a bad condition or an open repair still blocks the instrument.
- **Preventive** maintenance does not block an instrument, even if unfinished.
- Only **Fail** blocks. An "Adjusted" or blank result does not.
- An instrument with no calibration record that is not exempt is not usable.
- A failed instrument becomes eligible again when a **newer** calibration without a Fail result is recorded. It must still pass the other checks.

### 9.4 Step four: availability

| Usable? | On a bench now? | Availability shown |
|---|---|---|
| Yes | Yes | **Available on Bench** |
| Yes | No | **In Storage** |
| No | Either | **Not Available** |

---

## 10. Is a test bench ready?

For every required instrument type, the database counts the instruments that are:

1. currently assigned to that bench,
2. of that type, **and**
3. usable.

It compares the count with the required quantity. If there are too few, it reports how many are **short**.

| Bench result | Meaning |
|---|---|
| **Ready** | Every requirement is met |
| **Not Ready** | At least one requirement is short |
| **Review - no requirements** | Nothing has been listed, so readiness cannot be judged |

Inactive benches are left out.

### Worked example: bench TB-02 (Power Board Test)

| Required type | Needed | Assigned to TB-02 | Usable | Result |
|---|---|---|---|---|
| DC Power Supply | 2 | PSU-002, PSU-003 | 1 (PSU-003 is overdue) | **Short by 1** |
| Digital Multimeter | 1 | DMM-002 | 1 | Met |
| Electronic Load | 1 | ELD-001 | 1 | Met |
| Oscilloscope | 1 | OSC-003 | 0 (overdue) | **Short by 1** |

**Result: Not Ready.** Two instruments are physically there but cannot be used. A simple list of what is on the bench would have missed this.

---

## 11. Rules that protect the data

### 11.1 The original business rules

These were written in Phase 1.

| # | Rule | How the database enforces it |
|---|---|---|
| 1 | Each instrument is uniquely identified | Unique ID and unique instrument tag |
| 2 | Each calibration belongs to one instrument | Required link with referential integrity |
| 3 | An instrument has at most one active bench assignment | Automatic check on the assignment table |
| 4 | Each maintenance record belongs to one instrument | Required link with referential integrity |
| 5 | A calibration has a date and a next due date | Both fields are required |
| 6 | Each calibration identifies its provider | Required link to PROVIDER |

### 11.2 Checks added during building

| What is blocked | Why |
|---|---|
| Two assignments for one instrument with overlapping dates | A device cannot be on two benches at once |
| Assignment or release dates in the future | The system does not handle reservations |
| A release date before the assigned date | Impossible history |
| An active assignment to an inactive bench | That bench is not in use |
| Choosing an inactive technician for a new calibration or maintenance record, or changing a record to one | They are not taking new work |
| A calibration date in the future | A calibration being recorded must already have happened |
| A next due date before the calibration date | Impossible schedule |
| A repair date before the maintenance date | Impossible history |
| An exempt instrument with no reason | Exemptions must be justified |
| A repeated instrument tag or bench code | Labels must identify one thing |
| The same type listed twice for one bench | Prevents conflicting quantities |
| A required quantity below 1 | A requirement of nothing is meaningless |
| Values outside the allowed lists (type, condition, result and so on) | Keeps spelling and meaning consistent |

**Moving an instrument on the same day is allowed:** one assignment can end on the date the next one starts.

Older records that involve a now-inactive technician or bench are kept and can still be seen. Drop-down lists label inactive entries "(inactive)".

### 11.3 How the harder checks work

Simple checks use Access **validation rules**. For example, a quantity must be 1 or more.

Some checks need to look at other records, such as finding an overlapping assignment. These use **data macros**. A data macro is a small automatic check attached to a table. It runs when a record is saved, whether the entry came from a form or directly into the table. This project uses them on three tables: INSTRUMENT_ASSIGNMENT, CALIBRATION and MAINTENANCE.

---

## 12. Queries: the questions the database answers

A **query** is a saved question. It reads the tables and produces a result that is always based on the data as it is now. There are 11 saved queries.

### The three most important

| Query | Question | In plain words |
|---|---|---|
| `qryInstrumentStatus` | Can each instrument be used, and where is it? | Combines the latest calibration, condition, open repairs and current bench. This is the heart of the application |
| `qryBenchReadiness` | Which benches are ready? | Gives one overall result for each active bench |
| `qryCalibrationDue` | What needs calibration? | Lists overdue, due-soon and never-calibrated instruments. Leaves out retired and exempt ones |

### Building blocks

These do one small job so that other queries can reuse it.

| Query | Job |
|---|---|
| `qryLatestCalibration` | Picks the newest calibration for each instrument |
| `qryActiveAssignment` | Finds where each assigned instrument is now |
| `qryOpenCorrective` | Finds instruments with unfinished corrective work |
| `qryBenchRequirementCheck` | Compares needed and usable counts for each bench requirement |

```text
 qryLatestCalibration ---+
 qryActiveAssignment ----+--> qryInstrumentStatus --> qryBenchRequirementCheck --> qryBenchReadiness
 qryOpenCorrective ------+             |
                                       +--> qryCalibrationDue
                                       +--> qryAssignedNotUsable
```

### Follow-up and history

| Query | Shows |
|---|---|
| `qryAssignedNotUsable` | Instruments on a bench that should not be used |
| `qryOpenMaintenance` | Maintenance that is not completed |
| `qryCalibrationHistory` | All calibrations, with certificate, provider and technician |
| `qryAssignmentHistory` | Where each instrument has been |

---

## 13. Screens and reports

### 13.1 Main menu

The main menu opens when the database starts. It has two columns.

| Enter and update data | Reports and decisions |
|---|---|
| Instruments | Instrument Availability |
| Test Benches | Calibration Due and Overdue |
| Record a Calibration | Bench Readiness |
| Record Maintenance | On a Bench but Not Usable |
| Bench Assignments | Open Maintenance |
| Technicians | Calibration History |
| Calibration Providers | Assignment History |

### 13.2 Data entry screens (forms)

| Screen | What you do there |
|---|---|
| **Instruments** | View or edit one instrument. Three tabs show its calibration history, maintenance history and bench assignments |
| **Test Benches** | View or edit a bench. Side by side lists show what it requires and what has been assigned to it (current ones first). A button opens the readiness report |
| **Record a Calibration** | Enter calibration results |
| **Record Maintenance** | Report a fault or update a job |
| **Bench Assignments** | Place an instrument on a bench, or release it |
| **Technicians** | Manage staff records |
| **Calibration Providers** | Manage provider records |

A list shown inside another screen is called a **subform**. Each data entry screen has a **Main Menu** button. Drop-down lists show readable names and tags, so you do not have to remember ID numbers.

### 13.3 Reports

| Report | What it shows |
|---|---|
| **Instrument Availability** | Every instrument with its status and location, with colour highlighting. "(open job)" marks unfinished corrective work |
| **Calibration Due and Overdue** | The calibration to-do list |
| **Bench Readiness** | Each active bench, what it needs, and what is short |
| **On a Bench but Not Usable** | Problem instruments still assigned to benches. An empty list means none were found |
| **Open Maintenance** | Unfinished jobs and reported faults |
| **Calibration History** | The calibration record of every instrument |
| **Assignment History** | Past and present bench assignments |

---

## 14. How to open and use it

### 14.1 What you need

A Windows computer with the desktop version of **Microsoft Access**. The database was built with Access version 16. It has not yet been tried on a second computer.

### 14.2 Opening it

1. **Make a copy of the file first** if you want to experiment.
2. Open `CalibrationBench.accdb`.
3. If a yellow security bar appears, click **Enable Content**. Do this only for a copy that came from someone you trust. Until then, Access blocks some features.
4. The main menu should appear.

### 14.3 Basics of entering data

- **Important:** entry screens may open on an existing record. To add something, first click the **new record** button (the arrow with a star at the bottom of the screen). Typing over a record changes history.
- Access saves a record when you move off it. **Shift + Enter** saves it immediately.
- If an entry is rejected, read the message. Correct the entry, or press **Esc** (twice if needed) to cancel it.
- Close and reopen a report to see recent changes.

### 14.4 Common tasks

**Check whether an instrument can be used**
Open **Instrument Availability**, find the tag, and read the Availability and Bench columns.

**Check whether a bench is ready**
Open **Bench Readiness**.

**Record a calibration**
Open **Record a Calibration**, start a new record, choose the instrument, provider and technician, then enter the dates, result and certificate number.

**Report a fault**
1. Open **Record Maintenance** and start a new record.
2. Choose the instrument and technician, set Type to **Corrective** and Status to **Reported**, and describe the fault.
3. If appropriate, change the instrument's Condition on the **Instruments** screen.

The open corrective job blocks the instrument immediately.

**Finish a repair**
1. Open that maintenance record, set Status to **Completed** and enter the Repair Date.
2. If you changed the Condition earlier, set it back to **Serviceable** yourself. This does **not** happen automatically.

**Move an instrument to another bench**
1. Find its current assignment (for example, on the **Bench Assignments** tab of the Instruments screen) and enter a **Released Date**.
2. Add a new assignment for the new bench.

The release must come first.

**Add a new instrument**
Open **Instruments**, start a new record and fill in the tag, type and condition. Until it has a calibration record or is marked exempt, it is not usable.

### 14.5 If something is rejected

| What you tried | Likely fix |
|---|---|
| Assigning an instrument that is already on a bench | Release the current assignment first |
| Entering overlapping dates | Check the instrument's earlier assignments |
| Using a future date | Use today or an earlier date |
| Choosing an inactive technician or bench | Choose an active one |
| Deleting something that has history | Keep it. Mark an instrument **Retired**, or a technician or bench inactive |

Before marking a bench inactive, release its instruments. The database does not currently do this or require it.

---

## 15. A tour of the sample data

The sample data was designed so that normal cases and unusual cases can both be seen.

### 15.1 How much there is

| Item | Count |
|---|---|
| Instruments | 24 |
| Calibrations | 59 |
| Maintenance records | 9 |
| Bench assignments (past and present) | 21 |
| Bench requirements | 13 |
| Technicians | 6 (one inactive) |
| Calibration providers | 4 (one internal, three external) |
| Test benches | 6 (one inactive) |

On November 30, 2026: **15 instruments are usable** (14 available on a bench and 1 in storage), and **9 are not available**.

### 15.2 The benches

| Bench | Name | Location | Result |
|---|---|---|---|
| TB-01 | PCB Functional Test (PCB means printed circuit board) | Room 101 | Ready |
| TB-02 | Power Board Test | Room 101 | Not Ready |
| TB-03 | RF Module Test (RF means radio frequency) | Room 204 | Ready |
| TB-04 | Incoming Inspection | Receiving | Ready |
| TB-05 | Rework and Debug | Room 110 | Review - no requirements |
| TB-06 | Legacy Test Station | Storage Bay | Inactive, not assessed |

### 15.3 Instruments worth looking at

| Tag | What it shows | Result |
|---|---|---|
| DMM-001 | A healthy instrument on TB-01 | Available on Bench |
| DMM-004 | Due soon, with an "Adjusted" result | Still available |
| DMM-005 | Failed calibration, quarantined, repair open (calibration date status is still "Current") | Not Available |
| DMM-006 | Exempt from calibration | Available |
| PSU-003 | Overdue but still sitting on TB-02 | Not Available |
| PSU-004 | Fine, but not on any bench | In Storage |
| FGN-002 | Due December 7, 2026 | Available until it becomes overdue on December 8 |
| FGN-003 | Retired | Not Available |
| LCR-002 | Needs repair, with an open job | Not Available |
| SPA-002 | Never calibrated | Not Available |

### 15.4 A five-minute demonstration

Use a **copy** of the database. These expected results assume the data is unchanged and the date is November 30, 2026.

1. Open **Bench Readiness**. TB-01 is Ready.
2. In **Record a Calibration**, add a new record for `DMM-001`: choose a provider and an active technician, use today's date, set the next due date a year ahead, and set Result to **Fail**.
3. Reopen **Bench Readiness**. TB-01 is now **Not Ready** because its only multimeter failed.
4. Open **On a Bench but Not Usable**. `DMM-001` appears.
5. In **Bench Assignments**, try to add a second active assignment for `OSC-001`. The database refuses.

---

## 16. Testing

### 16.1 Automated tests

Scripts ran **69 checks** against copies of the finished database, and all passed on the final run. They tested that bad entries are rejected, valid ones are accepted, and queries give the expected results.

Separately:

- a script entered records through five data entry screens: the 4 valid records saved and the 5 invalid ones were rejected;
- all 14 main menu buttons opened the right screen or report, and one **Main Menu** return button was also tried;
- screenshots of the eight main screens, including the main menu, and the first page of each of the seven reports were reviewed.

### 16.2 Challenge tests

The course asks groups to deliberately try to expose weaknesses.

| Challenge | First result | What happened next |
|---|---|---|
| A calibration is recorded as **Fail** | **Problem:** the instrument still showed as available and its bench as ready | The usability rule was changed. The retest passed |
| Due dates of yesterday, today, 30 days ahead and 31 days ahead | Worked as intended | No change needed |
| Two past assignments with **overlapping dates** | **Problem:** the database accepted them | The check was strengthened. The retest passed |

Finding these problems was useful: each one led to a better database.

Other problems were found and fixed during building too. For example, an early version of the bench readiness query gave wrong counts and was rewritten.

### 16.3 Checks done by hand

The group also moved an instrument to another bench through the assignment form, confirmed that a required quantity of zero and a duplicate instrument tag were rejected, confirmed that an instrument with calibration history could not be deleted, and worked out the readiness of TB-02 by hand, which matched the report.

---

## 17. How the project developed, and how AI was used

### 17.1 The three phases

| Phase | Focus | Main outcome |
|---|---|---|
| **1. Proposal** | Define the problem, users, scope and rules | Five initial ideas for tables: instrument, test bench, calibration record, technician and maintenance record |
| **2. Design** | Design the tables and relationships and organize the data properly | Six main tables and two junction tables |
| **3. Building** | Build and test the working application | The Access database described here |

### 17.2 Important design changes

| Change | Reason | When |
|---|---|---|
| Added a PROVIDER table | A rule required a calibration provider, but nothing stored one | Phase 2 |
| Added bench requirements | Readiness cannot be judged without knowing what a bench needs | Phase 2 |
| Added assignment history | Moving an instrument should not erase where it was | Suggested by AI and accepted in Phase 1; added to the design in Phase 2 |
| Removed the manufacturer field | No decision used it, and it caused a data design problem | Phase 2 |
| Calculate calibration status instead of storing it | A stored status would go out of date | Phase 2 |
| A failed calibration or open corrective job blocks use | Testing showed a failed instrument could appear ready; the repair rule closes a similar gap | Phase 3 |
| Stronger date and inactive-record checks | Prevent impossible or misleading records | Phase 3 |

Phase 1 also decided to leave out automatic email reminders (a due-date report meets the need instead) and live instrument monitoring (it belongs to automation, not this database).

### 17.3 How AI was used

- **Phases 1 and 2:** the phase reports record using **ChatGPT** to critique the proposal and design. Suggestions were accepted, changed or rejected.
- **Phase 3:** **Claude Code**, an AI coding assistant from Anthropic, built the Access application from the Phase 2 design. This included the tables, rules, queries, screens, reports and made-up sample data. It also made later corrections in response to written project reviews, ran the automated tests, suggested the challenge scenarios and drafted technical text for the report. It wrote this guide.

Using AI does not transfer responsibility. The course requires the group to check the work, make the decisions, and be able to explain the application.

---

## 18. Design quality and limitations

### 18.1 Organizing the data well

Database designers use **normalization** to avoid storing the same fact in several places, which can lead to records that contradict each other. The levels are called normal forms (1NF, 2NF, 3NF, 4NF).

In simple terms, this design:

- keeps one value in each field;
- stores provider and technician details once and links to them by ID;
- keeps two separate kinds of repeating information, what a bench **requires** and where instruments **have been**, in separate tables.

The group's Phase 2 report argues that the design meets fourth normal form (4NF). The Phase 3 changes added no tables or fields, so that reasoning still applies.

### 18.2 Model numbers and instrument types

Each instrument record stores both a model number and an instrument type. The design rule is that **a model number does not determine the instrument type**. A model number is treated as a description of the device, so the type is recorded for each instrument.

This matters for normalization. If a model number always fixed the type, the same fact would be repeated across instruments and the type would belong in a separate table. Because it does not, no separate table is needed. This depends on the rule above; the database data alone could not prove it either way.

### 18.3 Known limitations

- Only a **Fail** result blocks use. Adjusted and blank results do not.
- Finishing a repair does not reset the instrument's condition.
- A bench can be marked inactive while instruments are still assigned to it.
- Instrument types are a fixed list. Adding a type means updating it in more than one place.
- Future assignments cannot be planned.
- A past calibration or maintenance record cannot be newly entered under a technician who is now inactive.
- There are no user accounts or permissions.
- There are no automatic reminders.
- Existing records can be edited, so history depends on users adding new records instead of overwriting old ones.

### 18.4 Possible future improvements

- Decide how Adjusted and blank results should affect use.
- Prompt the user to update the condition when a repair is completed.
- Stop a bench being deactivated while it still has instruments.
- Add reminders and user permissions if the project grows.

---

## 19. Glossary

| Term | Meaning |
|---|---|
| **Access** | Microsoft's desktop database program |
| **`.accdb`** | An Access database file |
| **Active assignment** | An assignment with no release date |
| **Calibration** | Checking that an instrument measures correctly |
| **Corrective maintenance** | Work to fix a fault |
| **Data macro** | An automatic check or action attached to a table |
| **ERD** | Entity Relationship Diagram: a picture of the tables and their links |
| **Exempt** | Does not require scheduled calibration |
| **Field** | One column of a table |
| **Foreign key (FK)** | A value that points to a record in another table |
| **Form** | A screen for viewing and entering data |
| **Junction table** | A table that connects other things, often with details about the connection |
| **Normalization** | Organizing data to reduce repetition and contradictions |
| **Preventive maintenance** | Routine work to prevent faults |
| **Primary key (PK)** | The value that uniquely identifies a record |
| **Query** | A saved question that retrieves or calculates information |
| **Record** | One row of a table |
| **Referential integrity** | The guarantee that links point to records that exist |
| **Report** | A formatted, readable presentation of results |
| **Subform** | A form shown inside another form |
| **Table** | A collection of records of one kind |
| **Test bench** | A work station used for testing |
| **Usable** | Passes all four checks in section 9.3 |
| **Validation rule** | A condition that data must meet to be saved |

---

## 20. Files in this repository

| File or folder | What it is |
|---|---|
| `CalibrationBench.accdb` | The working application |
| `GUIDE.md` | This guide |
| `README.md` | Short overview |
| `screenshots/` | Schema, main menu and bench readiness report |
