# STRATUM Phase 1 POC – walkthrough narration script

Voice: Microsoft Zira Desktop (built-in Windows voice, rate +2). One sentence = one subtitle line.

Video: `stratum-walkthrough.mp4` (1920x1080, 30 fps, 6 min 25 s) with subtitles in `stratum-walkthrough.srt` (also embedded as a soft subtitle track).

| Scene | Title | Layout | Length |
|---|---|---|---|
| S00 | Title card | card | 8.1 s |
| S01 | Sign in | single-desktop | 18.3 s |
| S02 | Technician – checklist and red flag | single-mobile | 47.5 s |
| S03 | Technician – capture and AI check | single-mobile | 53.8 s |
| S04 | Confirm the update and CMMS sync | side-by-side | 41.7 s |
| S05 | Corrective work and approval | side-by-side | 40.4 s |
| S06 | Glasses view and escalation | side-by-side | 36.8 s |
| S07 | AI Assistant | single-mobile | 33.3 s |
| S08 | Reliability engineer – RCA | single-desktop | 41.9 s |
| S09 | Site manager – PM labor hours saved | single-desktop | 29.4 s |
| S10 | Site admin – work types and AI map | single-desktop | 22.8 s |
| S11 | Closing card | card | 11.1 s |

## S00 – Title card

**On screen:** Title card: STRATUM Smart Maintenance – Phase 1 POC walkthrough.

**Narration:** Welcome to the STRATUM Smart Maintenance Phase 1 proof of concept walkthrough. This is a short tour of the working demo.

## S01 – Sign in

**On screen:** Login page with the list of demo logins.

**Narration:** We start at the sign in page. It lists the demo logins. There is a technician, a planner or supervisor, and a reliability engineer. There is also a site manager and a site admin. The CMMS, AI, speech and glasses are mocked behind clean interfaces.

## S02 – Technician – checklist and red flag

**On screen:** Phone view. My jobs counters, work order 104201, checklist steps, deflection reading 15 then 10 millimetres, red flag raised and cleared.

**Narration:** Alex Rivera is a technician at Northgate. The My jobs screen shows counters for assigned, in progress, red flags and pending sync. Alex opens work order 104201. It is the monthly PM on inbound conveyor drive CNV-NDC-014. Alex taps Start job. First, Alex confirms lockout and tagout, then the guard step. Next, Alex records belt deflection at 15 millimetres. That raises a red flag, an out-of-range reading. The approved range is 8 to 12 millimetres, and the screen shows the next approved action. Alex adjusts the belt and measures again. The new reading is 10 millimetres, so the red flag clears. Red flags come from fixed rules, not from AI.

## S03 – Technician – capture and AI check

**On screen:** Phone view. Remaining readings, live machine data card, finding with labor hours and repair action, No parts used, photo as proof of completion, AI check result, red flag raised.

**Narration:** Alex records the remaining readings. The live machine data card is a simulated, read-only feed, which is change request CR-05. There is no machine control. Operating machines from the glasses, CR-06, is deliberately not built. Alex adds a finding, belt edge wear on the drive side. Then 1.5 labor hours and a repair action. No parts were used, so that switch goes on. A photo is added and marked as proof of completion. Next, Alex taps AI check. It compares the photo with the approved steps. It also compares it with the last PM on this asset, work order 103013. It reports a possible issue. The same belt wear was recorded last time and appears to have progressed. Alex decides, and raises it as a red flag. AI only suggests.

## S04 – Confirm the update and CMMS sync

**On screen:** Left: technician reviews AI draft and confirms. Right: site admin CMMS connection, simulated outage, Retry now, status changes from pending to synced.

**Narration:** On the left, Alex reviews the AI draft. It shows a summary, and each field with its source. Alex checks it, then taps Confirm the update. Nothing reaches the CMMS until the technician confirms. On the right, site admin Dana is on CMMS connection. Dana has switched on Simulate lost connection. So Alex's update shows as pending, and nothing is lost. Dana switches the connection back and taps Retry now. The update changes to synced. The status badge shows when an update is waiting to sync. Retries never create a second work order, so duplicates are prevented. The technician does not need to do anything again.

## S05 – Corrective work and approval

**On screen:** Left: technician requests corrective work and sends for approval. Right: planner approves, Repair work order created.

**Narration:** Alex found belt wear, so a repair is needed. On the left, Alex taps Request corrective work. The request reads Replace drive belt on CNV-NDC-014. Alex taps Send for approval. On the right, planner Priya opens Corrective work. Priya sees the request is pending, and opens it. Priya clicks Approve and create work order. A new Repair work order is created and queued for the CMMS. The request stays linked to its source work order, 104201. The planner stays in control of what becomes a work order. Corrections to confirmed work always go through new corrective work.

## S06 – Glasses view and escalation

**On screen:** Left: glasses view of work order 104203 with red flag for vibration, Escalate to supervisor. Right: planner Escalations and handovers page, escalation closed with a resolution.

**Narration:** On the left is the glasses view, on work order 104203. It is a PdM survey of sortation motor SRT-NDC-05. It shows one step at a time, in large type. Voice prompts guide the technician, and a live machine data strip sits on screen. Vibration reads 5.8 millimetres per second. That is above the 4.5 limit, so a red flag appears. The technician chooses Escalate to supervisor. On the right, the planner's Escalations and handovers page shows the escalation. Priya reviews it and closes it with a resolution.

## S07 – AI Assistant

**On screen:** Phone view. AI Assistant question about motor mount bolt torque, answer with numbered sources and revision.

**Narration:** Now the AI Assistant. Alex asks, What is the torque for the motor mount bolts? The answer quotes the approved conveyor drive manual. It cites the fastener torque values section. Numbered sources and the revision are shown below the answer. So Alex can check the original document. The assistant answers only from approved documents. Every claim points to a numbered source. Alex can open the manual to confirm the value. Retrieval respects site access. Alex only sees Northgate records.

## S08 – Reliability engineer – RCA

**On screen:** Desktop. RCA-0001, timeline, draft fishbone, candidate causes, verification, Approve RCA.

**Narration:** Omar is the reliability engineer. Omar opens RCA-0001. It covers repeated drive end bearing failure on sortation motor SRT-NDC-03. The RCA timeline is built from work history, alarms and PdM readings. It works from records, so the review does not start from a blank page. Beside it sits a draft fishbone. It lists candidate causes, each with its evidence. The draft is only a starting point for the reliability review. Omar reviews the evidence and verifies the causes. Approve RCA unlocks only when no unverified cause remains. Once every cause is verified, Omar approves the RCA.

## S09 – Site manager – PM labor hours saved

**On screen:** Desktop. PM labor hours saved page, baseline versus post-implementation, matched groups, missing actual hours flagged, baseline method approved.

**Narration:** Grace is the site manager. Grace opens PM labor hours saved. The page compares a baseline with post-implementation PMs. The baseline uses comparable PMs from before go-live. Groups are matched on the same asset and the same job plan. Missing actual hours are flagged, so gaps are visible. Hours are never guessed for jobs where they are missing. Grace can see which jobs are included in each group. Grace approves the baseline method.

## S10 – Site admin – work types and AI map

**On screen:** Desktop. Work types and required fields, then Client requests and AI map page.

**Narration:** The site admin also sets up work types. For each type, the admin chooses the required fields. The admin also decides whether a documented exception is allowed. The Client requests and AI map page lists change requests CR-01 to CR-06. It shows what the POC includes for each request, and where AI is and is not used in each step.

## S11 – Closing card

**On screen:** Title card: Thank you – STRATUM Phase 1 POC.

**Narration:** Everything shown is demo data only. The next step is the paid Discovery phase. It will confirm the CMMS, the glasses device and AI accuracy.

Total: 930 words, about 6.5 minutes of narration before pauses.
