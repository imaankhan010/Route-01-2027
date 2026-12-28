# Route 01 - 2027

A personal goal planner for 2027. The whole app is the single file `index.html`: plain HTML, CSS and JavaScript, with no build step.

## Deploying
GitHub Pages serves this repo from `main`. Every push to `main` goes live in a minute or two. To update the site, edit `index.html`, commit and push.

**This repo is public.** Never commit personal goals, notes, backups, email addresses or study files. Personal data stays in the browser. New plans start with no goals of the owner's own (`DEF.goals`, `starterNotes()` are empty on purpose).

## Keep these
- **Two themes, switchable on every page:**
  - **Topo:** a dark contour map with a glowing trail and gold accents.
  - **Road:** a white page with a black road, white dashes and yellow accents.
- **Landscape, squiggly roadmaps.** Zooming in shows more detail. Tapping a stop opens the card below.
- **Chapter card:** tapping a stop on a goal's roadmap or on the home page opens a dark card beside it (`#chap`, `chapHTML()`), laid out like the owner's own picture (its lettering and yellow button too) but dark in both themes, as the owner asked: finish date, title, one row per subtopic with a ring and its planned day, and one big button. A row or the button opens that subtopic's points to tick. "Edit date, notes and steps" and, on the home page, "Today's points and more" open the side panel, so keep those buttons. Finished days open a card of what was ticked (`openPast()`).
- **Unlocking:** finished parts are bright and colourful. The future stays dull grey with locks, and the next stop pulses.
- **Weekly and daily roads:** on the home page, Week is one road for the whole plan with a stop per week, named "28 Dec to 3 Jan", and Day is the chosen week with a stop per day (`roadSpans()`, `spanInfo()`, `drawRoad()`). Tapping a stop opens a dark card (`planHTML()`) with all the Maths and Chemistry points in it, both subjects always listed, also on one-subject days ("No new Chemistry today. Next is ..."). The page below follows the stop. The pulsing stop is today, not the first unfinished one; past stops with work left show a yellow ring. "Mixed" follows the page theme here, because a stop holds both subjects. Month still has a stop per goal.
- **Progress in colour:** the daily road starts with an "Earlier" stop for the work finished before that week. The road lights up bit by bit, never a whole stretch at once: every tick lights a bit more of the stretch leading to that stop (`part` in `buildMap()`), and the stick man (standing on the glowing dot in Topo) walks along with it (`walk()`), back again on unticking. On the daily and weekly roads he walks today's stretch, and ticking a point from another day moves him too. In Month he is on the goal ticked last. When a card or list covers the map, the walk waits until it closes (`playWait()`). Every map opens where the progress is, not in the middle.
- **Major flags:** big flags on the stops where Chemistry is finished, each Maths paper is finished and past papers begin (`flagsOf()`, `flagSVG()`), on every map and in the day and week cards. Dates come from the plan and nothing is saved. Grey until reached, then gold. A stop with a flag has its words below it.
- **Tests in sight:** a line above the home page roadmap says when the next review test is (`testStrip()`), and opens a card with every test day and its topics (`testsHTML()`). Stops with a test carry a tag with the date (`testTag()`): solid blue for the next test, outlined for later ones, green once marked. Coming tests are worked out from the plan each time (`testPlan()`) and never saved: an unfinished topic counts as finished on its last planned day, and each test as passed. Use `testsOn()` to show a day's tests; `testsFor()` is only right up to today.
- **Current stop:** green fading to yellow. The trail around it is its own colour (blue for the first stop), turns green at the stop, then fades to yellow towards the finish (`fades` in `buildMap()`).
- **Re-planning:**
  - Missed days are shared out over the remaining days, capped at double the normal daily time.
  - Overdue milestones get re-spread between 3 days from today and the finish date. Chemistry and Maths topics up to a week late only carry their open points over, so one late topic does not move the whole plan. After a week they are re-spread, but only up to the end of the syllabus, so past papers keep their two months.
  - If catching up isn't possible, offer "Add 4 weeks".
  - Always show a "Your plan was adjusted" note.
- **Getting ahead:** a point ticked before its planned day comes off that day (`p.early`, `dayLoads()`, `isClear()`). The day gets lighter, or clear, and a clear day never counts as missed. No other point, date or free weekend moves. Each change is listed in "Your plan was adjusted" (`aheadNotes()`) and shown when ticking. Unticking puts it back.
- **A day holds only its own points:** the home page and a stop's side panel list the points planned for that day (`dayWork()`), plus any still open from earlier days. They never refill from later days. When the day's points are all ticked, the stop finishes by itself (`isFin()`) and says so.
- **Topics finish by their points:** a milestone with syllabus points is done only when all of them are ticked (`byPts()`, `setMs()`), never by hand, and `norm()` puts saved plans right. Milestones without points, such as past papers, are ticked by hand.
- **All points:** a pull-up list on the home page (`#sheet`) with every Chemistry and Maths point and its planned day. Ticks are the same ones as everywhere else.
- **My folders:** a card for every goal under the home page roadmap, with add, edit, delete and undo. A folder is a goal. The sidebar and the cards are the same list in the same order (`folderGroups()`).
- **Folders inside folders:** plain subfolders in `S.folders`, with no dates and no effect on the plan. Files upload into any folder.
- **Vision board:** draggable sticky notes on their own page (`#vision`), saved in `S.notes`.
- **Calendar:** the owner's Google Calendar embedded on its own page (`#calendar`). The site is public, so the account email is typed in on the page and kept only in localStorage `route01-calendar`. Never put it in this repo, `S` or a backup.
- **My stick man:** his own page (`#man`) with hair, hats, glasses, extras, a name, ways of getting around and finishing moves. All of it is drawn in code by `fig()` from the lists in `GEAR`, and saved in `S.man`. He looks the same on every map and in both themes. His name is personal data: never put it in this repo.
- **Unlockables:** `LOCK` holds what each special needs. They are worked out from the ticks each time (`studied()`), so unticking can lock one again, and he then falls back to the first choice. Locked ones can be tried on, on his page only.
- **Finishing moves:** when the day is done, his move plays over the whole screen (`playMove()`), then the confetti and "Day done". "Mix them up" takes turns through the unlocked ones. No moves under reduced motion.
- **Confetti:** ticking off one task throws a small burst; finishing all of the day's stops and review tests fills the screen with a "Day done" message (`actAndCheer()`). Never on unticking, and no confetti under reduced motion.
- **Ticked points are crossed off:** a line through the point's number and text (`ptRow()`), and a second tap undoes it. The home page, the day's card and the side panel keep the day's ticked points listed all day, so a mistake can be unticked. Points from earlier days stay listed until the end of the day they were ticked.
- **Asai slides:** the owner studies Chemistry from the Asai slide decks (60 decks, not in this repo). `SLIDES` maps every syllabus point to its slides. `planPts()` places a whole deck on one day: `CHEM_DAYS` holds the decks of each day, used while a topic still has its planned date (`chapEnd()`). Never add the decks themselves here: the site is public and they contain Cambridge past-paper questions.
- **Study week:** the owner asked on 28 Dec 2026 for only Chemistry that week, then Maths from Mon 4 Jan 2027 and heavy on Maths. `autoFocus()` holds it: 4 Jan to 21 Feb is Maths on Mon, Wed, Thu and Sat, Chemistry on Tue and Fri, tests on Sun, every other weekend free. From 22 Feb (past papers) both subjects are equal again. The wall poster printed before that no longer matches.
- **Maths papers:** the owner sits P1, P3, P5 and P6 (`MATH_PAPERS`, dates in `MATH_FROM4`), 15 hours a week. Maths points ticked before 4 Jan keep their day (`p.pre`). Do not move the days unasked. P2 and P4 stay in `SYL`, and a saved plan's own copies are kept in `S.dropped.gmath`.
- **Syllabus wording:** `SYL` holds every point of 0620 and of 9709 P1, P3, P5 and P6, checked against Cambridge's 2027 syllabuses, in their order. `norm()` copies it into saved plans by code and position, so never reorder or drop points: ticks and ratings hang on them.
- **Sidebar:** can be hidden and brought back.
- **Grown-up look:** no childish pastels and no sketchbook style. No pink or purple: the owner asked for green instead, paired with a strong blue (`BRIGHT`, `GCOL`).

## Data
Saved in the browser (localStorage key `plan2027v2`; never rename it, or saved plans disappear). When running as a Claude artifact, it also syncs through the artifact database. Backup and Restore are under Goals. Uploaded files are kept separately in the browser's IndexedDB (`route01-files`, 50 MB per file) and are not part of the backup.
