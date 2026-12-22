# AI Data Science & Predictive Analytics Internship — Masterclass 1

**Date:** 22nd December 2026<br>
**Program:** AICTE x IBM SkillsBuild — AI Data Science and Predictive Analytics Internship (organised by BharatCares)<br>
**Session:** Masterclass 1 — Data Preparation and Exploratory Data Analysis<br>
**Mode:** Live Interactive Session<br>
**Host:** Palak Tandon | BharatCares<br>
**Trainer:** Kartik Hooda | BharatCares (Associate Manager, Data Analytics Professional)

---

## Session Overview

The session took a messy Formula 1 dataset through the full preparation process: understand it, audit it, clean it, explore it and turn it into business questions. The work was done in Google Sheets with Gemini as the AI assistant and a prompt workbook shared by the trainer. It opened with a quick recap of the introduction given the previous day.

---

## Announcements

| Item | Details |
|---|---|
| Offer Letters | By **24th December** for students who have completed the learning plan |
| Certificates | Also mentioned as coming by 24th December |
| Learning Plan | Submit the LP form on time |
| Attendance | QR code / group link, open till **8:00 PM** on the session day. A personal email ID was said to be fine |
| Sponsoring Organisation | Must show **BharatCares** or **CSR Box** when registering |
| Next Masterclass | **28th December 2026** — Statistical Analysis and Data Visualization |
| Later Sessions | Python libraries and Google Colab will be covered |

> The orientation asked for the **same email ID** everywhere. Stick to that, even though a personal email was said to be acceptable for attendance.

---

## Recap: Why Data Matters

- Data is everywhere: payments, songs, map routes, cricket overs. The real question is whether anyone reads it well
- An F1 car has about **300 sensors**, produces **1.1 million data points per second** and **over 1 TB per car per race weekend**
- Teams use it to compare laps, choose set-ups, time pit stops, pick tyres and react to rain
- Decisions should rest on data and facts, not only on gut feeling

### From Racing to Business

| Step | In F1 | In an Organisation |
|---|---|---|
| Collect | Sensors | Sales, footfall, app clicks, payments, attendance |
| Clean | Trust | Fix errors before deciding on them |
| Analyse | Telemetry | Find the pattern that explains the result |
| Predict and act | Pit wall | Make the call faster than the competition |

---

## The Scenario

You are the data team at **Scuderia Rossa**, a fictional F1 team.

| Car | Driver | Profile |
|---|---|---|
| #5 | Luca Moretti | Team leader. Fast over one lap, strong in the wet |
| #27 | Adrian Costa | Consistent points scorer |

**Brief:** find what wins. Where do we win, where do we lose, and why?

**Story in the data:** points fell from **638 (2022) to 440 (2023)**, Papaya Racing took the 2024 title, and Scuderia Rossa won in 2025 with **652**. The task is to explain the turnaround with evidence.

### Poles vs Wins

| Season | Pole Positions | Race Wins |
|---|---|---|
| 2022 | 9 | 6 |
| 2023 | 2 | 0 |
| 2024 | 8 | 4 |
| 2025 | 12 | 8 |

Fast in qualifying (Saturday) does not guarantee a win in the race (Sunday). What happens between the grid and the flag?

---

## The Dataset

**File:** `F1_Race_Intelligence_Dataset.xlsx` — one row per driver per race.

| Feature | Value |
|---|---|
| Seasons | 4 (2022–2025) |
| Grands Prix | 88 (22 per season) |
| Drivers / Teams | 20 / 10 |
| Columns | 30 |
| Raw rows | 1,776 |
| Expected rows | 4 × 22 × 20 = **1,760**, so 16 are extra |

---

## Core Concepts

### Exploratory Data Analysis (EDA)

1. **What is in it?** Columns, types, meaning, size
2. **Can we trust it?** Missing values, duplicates, typos, impossible numbers
3. **What patterns show?** Who scores, where, in what conditions, over time
4. **What should we ask?** Sharp questions for deeper analysis

### Anatomy of a Good Prompt

| Part | Example |
|---|---|
| Role | "I am a data analyst at a racing team." |
| Context | What the data is and where it lives |
| Task | One clear job, in numbered steps |
| Guardrails | "Do not change the data. Do not invent values." |
| Output | Table, formula or list |

- **Weak:** "check this data for problems"
- **Strong:** states the role, describes the sheet, lists each check (duplicates, inconsistent names, invalid dates, numbers stored as text, impossible values), asks for column + example + fix, and says not to change the data

### Four Rules for Working with AI on Data

1. **Never touch the raw sheet.** Work on a duplicate
2. **Audit before you fix.** List problems first
3. **Verify every number.** Check the AI's claims with a filter
4. **AI suggests, you decide.** You sign off

---

## Practical Walkthrough

**Six stages:** Set up → Understand → Audit → Clean → Explore → Question

### 1. Set Up

```
1. Open the shared dataset → File → Download → Microsoft Excel (.xlsx)
2. Open a new Google Sheet → File → Import → Upload → Browse
3. Duplicate the data tab
4. Keep one as Race_Data_Raw, work on Race_Data_Clean
5. Download the prompt workbook and keep it open
```

Gemini is at the top right (**Ask Gemini**). Copilot, ChatGPT or Claude also work.

### 2. Understand the Data

| Prompt | What it asks | Output |
|---|---|---|
| Orientation | What can this data help a team decide, its size, 3 things to check | Short summary |
| Column meanings | For each column: meaning, type, known before or after the race, one use | Data library table |
| Grouping | Group columns by context | Grouped table |

**Data library:** a record of what every column means. Read all of it.

| Group | Columns |
|---|---|
| Race context | Race ID, season, round, date, Grand Prix, circuit, country, circuit type, total laps |
| Conditions | Weather, air temperature, track temperature, etc. |
| Team and driver | Team, driver, car number |
| Before the race | Practice long-run rank, grid position, qualifying gap to pole |
| Result | Finish position, status, points, laps completed, positions gained |
| Strategy and pace | Overtakes, pit stops, average pit stop time, tyre strategy, fastest lap, average lap time, top speed |

### 3. Audit

An audit is simply a check-up. Ask the AI to look for duplicate rows, inconsistent names or capitals, extra spaces, bad dates, numbers stored as text, impossible values and blank cells.

### 4. Clean

**a) Remove duplicates** — Select data → Data → Data cleanup → Remove duplicates → tick "Data has header row"

| Columns ticked | Result |
|---|---|
| Race ID only | Wrong: keeps only 88 rows (one driver per race) |
| Race ID + Team + Driver | Correct: removes exactly 16 duplicates |

**b) Trim spaces** — Data → Data cleanup → Trim whitespace (10 cells fixed). A hidden space makes two identical values look different, so check duplicates again afterwards (none found).

**c) Fix with a formula** — the standard method:

```
1. Insert a new column next to the problem column
2. Ask the AI for a formula, then paste and fill down
3. Check the results with a filter
4. Copy → Paste values only (Ctrl+Shift+V)
5. Delete the old column
```

| Problem | Fix used |
|---|---|
| Team names misspelt or in wrong capitals | Formula to standardise; a second "valid / invalid" formula to check |
| Impossible dates (e.g. month 13) | Formula to repair and show as DD-MM-YYYY |
| Points stored as text ("4 pts") | Strip "pts" and convert to a number |
| Top speed above 400 km/h | Divide by 10 |
| Negative laps completed | Make positive (-24 → 24) |
| Average pit stop time below 1 s or above 30 s | Treated as impossible and fixed by formula |

**Tips**
- Numbers align right and text aligns left, a quick way to spot numbers stored as text
- A formula can be hard-coded to exact spellings, so check what it marks invalid
- AI date repairs can be guesses. Compare with other rows that have the same Race ID

### 5. Explore

**Podium column** (finish position in column R, new column AE): "Yes" for positions 1–3, otherwise "No".

```
=IF(AND(ISNUMBER(R2), R2>=1, R2<=3), "Yes", "No")
```

**Championship pivot table**

```
1. Select the clean data → Insert → Pivot table → New sheet
2. Rows: Team
3. Columns: Season
4. Values: Points (SUM)
5. Untick "Show totals"
6. Name the tab Championship View and sort as needed
```

**Team summary** — poles, wins, podiums and points per season, styled in team colours. The formulas were not typed out live. These assume season in A2 and columns B (season), L (team), P (grid), R (finish), T (points), AE (podium):

```
Poles   =COUNTIFS(Race_Data_Clean!$L:$L,"Scuderia Rossa",Race_Data_Clean!$B:$B,$A2,Race_Data_Clean!$P:$P,1)
Wins    =COUNTIFS(Race_Data_Clean!$L:$L,"Scuderia Rossa",Race_Data_Clean!$B:$B,$A2,Race_Data_Clean!$R:$R,1)
Podiums =COUNTIFS(Race_Data_Clean!$L:$L,"Scuderia Rossa",Race_Data_Clean!$B:$B,$A2,Race_Data_Clean!$AE:$AE,"Yes")
Points  =SUMIFS(Race_Data_Clean!$T:$T,Race_Data_Clean!$L:$L,"Scuderia Rossa",Race_Data_Clean!$B:$B,$A2)
```

*Check your column letters first, as inserting or deleting columns can shift them.*

### 6. Question

The AI produced **12 business questions** and ranked them by priority. Twelve is only an example; use as many as the problem needs.

| Priority Area | Question | Why it matters |
|---|---|---|
| Performance | What is our average qualifying gap to pole and grid position, by season and circuit type? | Separates qualifying weakness from race problems |
| Strategy and pit stops | How does our average pit stop rank against other teams, and how many points are lost in slow-stop races? | Shows the championship cost of slow stops |
| Reliability and conditions | What is our DNF rate, and in what conditions? | A driver must finish to score; points to engine or grip issues |

**Circuit types:** a *street circuit* uses public roads; a *permanent circuit* is built for racing (e.g. Buddh International Circuit).

---

## Questions from the Session

| Question | Answer |
|---|---|
| Can I use Copilot or another assistant? | Yes |
| The prompts don't change the sheet | The AI gives a formula; you put it into the sheet |
| Different races have different lap counts. What about errors? | The column is laps *completed* by each driver, so a lower number may mean a DNF, not an error |
| Will the workbook work on other data? | Yes, the steps apply to any dataset (try Kaggle or Tableau sample data) |
| Will there be a recording? | Yes |

---

## Points to Double-Check

These are added while preparing the notes, to avoid copying mistakes into your own work.

- **Negative "positions gained" is valid.** It means the driver lost places. Do not remove the minus sign (finish position itself cannot be negative or zero).
- **Not every driver finished every race.** This was said during the lap check, but the data has DNFs. Use the status column.
- **The live dataset was only partly cleaned**, so pivot totals and podium results from the session are not final.

---

## Tasks to Complete on Your Own

- [ ] Fix driver and weather names (capitals, spaces)
- [ ] Convert remaining numbers stored as text, including lap times like 1:45.213 into seconds
- [ ] Handle blank and remaining impossible values
- [ ] Run the workbook's "recheck the clean tab" prompt
- [ ] Rebuild the pivot table and podium column on fully clean data
- [ ] Build the team summary in team colours
- [ ] Review all 12 business questions
- [ ] Fill in the attendance form

---

## Key Takeaways

- Keep the raw data untouched
- Decide what makes a row unique before removing duplicates
- Trim spaces, then check duplicates again
- A good prompt comes from understanding your data, not from fancy words
- AI assists; the analyst verifies and decides

---

## Upcoming Session

| Detail | Info |
|---|---|
| Date | 28th December 2026 (Monday) |
| Session | Masterclass 2 — Statistical Analysis and Data Visualization |
| Trainer | Kartik Hooda |
