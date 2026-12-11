# Indirect Tax Tracker — Project Context

## Purpose
The monday.com board the Tax Team uses to track indirect tax work. Internal stakeholders, especially the director, use it to see at a glance what each project is and what stage it's at. The board shows **active items only**. Completed work goes to a separate archive board so the history is kept.

## Boards (workspace: Tax Team, id 13010188)
| Board | ID | URL |
|---|---|---|
| Indirect Tax Tracker (active) | 18442788969 | https://mvetpartners.monday.com/boards/18442788969 |
| Indirect Tax Tracker - Archive | 18443316371 | https://mvetpartners.monday.com/boards/18443316371 |
| PREVIEW - Indirect Tax Tracker with Capacity (private, temporary) | 18443680164 | https://mvetpartners.monday.com/boards/18443680164 |

- The archive is a copy of the active board's **structure** (same columns, column IDs and groups), so moved items keep all their values.
- Each board's description links to the other board.

## Key columns (same IDs on both boards unless noted)
- Status `color_mm9qjjv8`: Open / In Progress / Ongoing / Complete
- Responsible Party: People column, `multiple_person_mm9x1rr5` on the tracker and `multiple_person_mm9x13pm` on the archive (added 2026-12-10). The old text column `text_mm9qqv39` is kept as "Responsible Party (old text)" until Sharon approves deleting it.
- Hours per week per person and Total Hrs (added 2026-12-10): IDs differ between boards, see the 2026-12-10 log.
- Project Name `dropdown_mm9qts5h` (an AI automation fills it in from the item name)
- Priority `color_mm9qpeaw`, % Complete `numeric_mm9q20tm`, End Date `date_mm9q9k8x`
- **Date Completed `date_mm9vw663`** (added 2026-12-08): set automatically when Status becomes Complete

## Groups (active board has 12; the first 10 exist on both boards with the same IDs)
Project Zero, Project Engine, Tax Notice, Tax Compliance, Audits, Admin, SOPs/ Process Improvement, Field Management/ Risk Mitigation, AI Build, Recruiting/ Resource Building, plus Trackers and IPO Readiness (active board only, added after 12-08)

## Automations on the active board
1. **Stamp completion date** (workflow 7927884075): when Status changes to Complete → set Date Completed to today.
2. **Auto-archive with 1-day delay** (workflow 7927887493): when Date Completed arrives + 1 day (9:00 AM America/Chicago), if Status is still Complete → move the item to the Archive board.
   - The delay gives the team a day to reopen an item before it moves.
   - **Known limitation:** the move action can only send items to one fixed group, so auto-archived items land in the archive's **Project Zero** group. The Project Name column still shows each item's real project.
3. Two older AI automations that fill in Project Name.

## Session log
### 2026-12-08
- Added the Date Completed column to the active board.
- Created the archive board by duplicating the active board's structure. Wrote descriptions on both boards that link to each other.
- Built automations 1 and 2 above.
- Moved the 19 items already marked Complete to the archive, each into its matching project group. Their Date Completed is blank because the actual completion dates aren't known.
- Active board: 33 items, none Complete. Archive: 19 items.
- **Reversed later the same day at the user's request:** all 19 items were moved back to their original groups on the active board so the team can review them on 2026-12-09. Active board: 52 items. Archive: empty.
  - These items have a blank Date Completed, so the auto-archive automation will not move them.
  - If anyone sets an item to Complete (even again), the date is stamped and the item archives at 9 AM the next day.
  - **Pending:** after the team review, archive whichever items the team confirms.
- Data issues to review on the active board (not changed):
  - Several Open items have End Dates in Jul–Oct 2026 that have passed. Examples: ECM Enterprise Solution, Project Zero - Initial Tax Engine Design, Factura, Sharepoint Hierarchy Design, Audit Strategy & SOP, Major COGS Repository, Project Engine - Build.
  - Personal Property & Real Estate Tax Build Out is Open but shows 75% complete.
  - Two archived items were Complete but showed 0% (Observations/Risk ID, Income/Indirect Blurred Lines).

### 2026-12-10
- Ryan (Sharon's boss) asked for **capacity planning** on the tracker: estimated effort per task so he can see who is overloaded, who has room, and whether hours line up with priorities.
- Board check (nothing changed on the board): 57 items, 19 Complete (still awaiting team review), 38 active. Two groups were added since 12-08: **Trackers** and **IPO Readiness** (12 groups now; neither has a Project Name dropdown label).
- Key finding: 16 of the 38 active items have more than one name in Responsible Party (e.g. "Matt/Sharon/Dave"), so one hours number per item cannot be attributed to a person.
- Recommended design (proposed to Sharon, **not built yet**): one hours column per person (Sharon, Matt, Dave, Amanda, Ryan), column totals on the board, plus a small dashboard (hours by person, filtered by Priority). Alternative: People column + single Effort column + Workload widget.
- **Later the same day:** Sharon changed Responsible Party to a single name on every item (verified: 59 items, 19 Complete, 40 active, none shared). This replaces the per-person-columns recommendation with a simpler one: **one Est. Hours column** plus a dashboard chart of hours by Responsible Party, stacked by Priority. Still not built.
  - Active item counts: Sharon 12, Amanda 11, Dave 10, Matt 6, Ryan 1. Critical/High items: Amanda 7, Matt 2, Sharon 2, Dave 1, Ryan 1.
  - Two new items have no Priority: Sales Tax Risk Review, Follow up with AZ notice- need POA.
- Sharon then asked how to capture helpers (e.g. Matt leads Use Tax Analysis/SAAS Review at 10 hrs/week, Sharon helps 5). Recommendation went back to **one hours column per person** (Sharon, Matt, Dave, Amanda, Ryan): Responsible Party stays the single accountable lead, and anyone spending time on an item enters hours in their own column. Still not built.
- **Archived the 19 Complete items** at Sharon's request (the pending item from 12-08): each moved to its matching project group on the Archive board. Active board: 40 items, none Complete. Archive: 19. Their Date Completed is still blank.
- **Built a private capacity preview** (the real tracker was not touched):
  - Board "PREVIEW - Capacity Planning (sample hours)", id 18443666274, private, https://mvetpartners.monday.com/boards/18443666274. A copy of the 40 active items (name, group, Status, Responsible Party, Priority, End Date) built from scratch so no automations came along. Adds Sharon/Matt/Dave/Amanda/Ryan Hrs columns and a Total Hrs formula.
  - Hours are **placeholders**: lead gets Critical 8, High 6, Medium 4, Low 2, no priority 3. Use Tax Analysis/SAAS Review shows Matt 10 + Sharon 5 as the shared-work example.
  - Private dashboard "PREVIEW - Capacity Dashboard (sample hours)", id 40922306: one hours total per person plus a chart of hours by Priority per person. Rendering not checked visually.
  - Delete both once the design is approved and built on the real board.
- Sharon confirmed the real board should only gain columns, and narrowed the design: **no hours column for Ryan** (Sharon, Dave, Matt, Amanda only). Ryan Hrs was removed from the preview board and Total Hrs rebuilt; the "Ryan - hours per week" widget on the preview dashboard is now orphaned.
- Sharon asked to make Responsible Party a **People column** like Owner (`multiple_person_mm9t1re`) on the New Location Tracker (board 18443146288). Proposed, not built: add a People column, fill it from the text names, then drop the text column after Sharon checks it. Likely accounts: Sharon Song 119906638, Matt Arnold 101935259, Dave Vervaecke 77069117, Amanda Vann 106620905; Ryan is probably Ryan Veters 74983852 (board subscriber) but **unconfirmed**.
  - Any new column must also be added to the Archive board or archived items lose those values.
- **Built capacity planning on the real boards** after Sharon approved (Ryan confirmed as Ryan Veters). Nothing existing was removed.
  - Tracker: new People column Responsible Party `multiple_person_mm9x1rr5`; hours columns (hours per week) Sharon `numeric_mm9xvvb7`, Dave `numeric_mm9xbvsb`, Matt `numeric_mm9xt1rf`, Amanda `numeric_mm9x4tha`; Total Hrs formula `formula_mm9xj24v`. Hours start blank.
  - Archive: same columns added, but monday would not allow reusing the IDs: people `multiple_person_mm9x13pm`, hours `numeric_mm9xsnhd` (Sharon), `numeric_mm9x1fp7` (Dave), `numeric_mm9x4581` (Matt), `numeric_mm9xc810` (Amanda), total `formula_mm9xapkv`. **Untested:** whether an archive move carries these new columns' values across, since the IDs differ.
  - People column filled from the text names on all 43 tracker items and 19 archive items, verified, none unmapped.
  - Old text column `text_mm9qqv39` renamed "Responsible Party (old text)" on both boards. **Pending:** delete it once Sharon has checked the people column.
  - Dashboard "Indirect Tax Capacity Dashboard", id 40923785, public in the Tax Team workspace: hours total per person, hours by Priority per person, items led per person by Priority. Rendering not checked visually.
  - Tracker now has 43 items (3 added by the team during the day).
- Sharon deleted the first preview board (18443666274). Built a **second private preview** to show Ryan: board "PREVIEW - Indirect Tax Tracker with Capacity (sample hours)", id 18443680164, https://mvetpartners.monday.com/boards/18443680164, with all tracker columns except Subitems, the 43 current items, and placeholder hours (lead gets Critical 8, High 6, Medium 4, Low 2, none 3; Use Tax Analysis/SAAS Review shows Matt 10 + Sharon 5). Responsible Party is plain text there to avoid sending the team another round of assignment notifications. Private dashboard "PREVIEW - Capacity Dashboard (sample hours)", id 40923856. The first preview dashboard (40922306) may still exist.
- Added "Hours per week by project, per person" to the preview dashboard 40923856 (hours summed by board group, the 10 project areas with items). Not yet added to the real Indirect Tax Capacity Dashboard (40923785).

### 2026-12-11
- Sharon approved the preview and asked to publish to the live board, keep hours already entered, and fill the rest with the preview's assumption.
  - Live tracker (46 items now): filled placeholder hours on the **34 items with no hours at all** (lead's column: Critical 8, High 6, Medium 4, Low 2, none 3). **11 items that already had hours were not touched.** Factura - Invoice Line Item Confirmation got none (Responsible Party is Ryan Veters + Matt Arnold; Ryan has no hours column).
  - Added "Hours per week by project, per person" (by board group) to the live Indirect Tax Capacity Dashboard 40923785.
  - **Unit mismatch to resolve:** the team's own entries look like total project hours (e.g. Alignment of sales tax filings: Matt 500, Sharon 300; Use Tax Analysis/SAAS Review: Matt 250), while the placeholders are on a per-week scale (2-8). Totals after the fill: Matt 959, Sharon 582, Amanda 243, Dave 208, dominated by the team's entries. Column descriptions and dashboard titles still say "hours per week".
- Sharon asked for a **Project Hours** field: the estimate of how long the whole project will take. Added a blank numbers column after Priority: `numeric_mm9y7dh4` on the tracker, `numeric_mm9yrghy` on the archive. Not filled, not yet on the dashboard. The per-person columns were not changed, so the unit mismatch above is still open (the team's large entries may really be project totals that belong in Project Hours).
- Sharon asked for a **refresh of all hours** on the live tracker, including Project Hours. Overwrote all 47 items:
  - Per-person (weekly): first assigned person with an hours column gets Critical 8, High 6, Medium 4, Low 2, none 3; other cells cleared; Use Tax Analysis/SAAS Review = Matt 10 + Sharon 5. Weekly totals now Sharon 63, Matt 58, Amanda 58, Dave 50.
  - Project Hours: weekly figure x 20 weeks (Critical 160, High 120, Medium 80, Low 40, none 60), my assumption since the previews had none. Board total 4,400.
  - **Previous values are saved in `Hours backup 2026-12-11.md`.** By the time of the refresh the team had already replaced the project-sized per-person entries with weekly-sized ones, including helper hours on about 9 shared items (e.g. Sales Tax Risk Review 5/10/10/5) and Project Hours such as 800 for Alignment of sales tax filings. Those were overwritten and can be restored from the backup.
  - Two items were Complete at the time (Prepare for SaaS law changes in CO and CA; Factura) and will auto-archive.
- **Still open:** the team enters hour estimates; delete preview board 18443680164 and preview dashboards 40923856 and 40922306 when no longer needed.

## Open ideas / next steps
- Put auto-archived items in their project groups: either one move automation per project group, or a "group by Project Name" view on the archive.
- Add a director summary dashboard (counts by Status/Priority, overdue items) on the active board.
