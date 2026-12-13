# Lord of My Life

A personal planner: big-picture project timelines (Gantt Chart), a fixed set
of Work categories (Research / Fellowships / Classwork / TA) plus a separate
Personal list, pomodoro focus sessions (Session), a monthly Budget, and an AI
assistant panel that can edit any of them.

## Stack

Vite + React, no router, no component library. `npm run dev` to run locally.

## Structure

This is intentionally a **single-file React app**: nearly all UI, state, and
styling lives in [src/research-planner.jsx](src/research-planner.jsx). `src/main.jsx` just mounts it.
Don't split it into multiple files/components unless the user asks — the whole
point is that one file is the source of truth for the whole app. The only
carve-outs in `src/` are the network/IPC seams — `sync.js`, `ai.js`, `gcal.js`
and `update.js` — which own remote and main-process calls and nothing else. (The AI assistant's agent loop
additionally lives under `electron/` because it has to run in the main
process — see "AI assistant".)

- **Design tokens** live at the top of the file in the `CSS` template string
  (`:root` custom properties: `--paper`, `--ink`, `--pine`, `--tomato`,
  `--font-display`, `--font-body`, `--font-mono`, etc.), injected via a
  `<style>` tag. Change colors/spacing/fonts there, not inline, unless it's
  a one-off. Every rule in `CSS` reads colors and fonts through these
  variables — never hardcode a color or `font-family` directly in a new
  rule, or it won't respond to the theme toggle.
- **All state flows through one `data` object** (`{ settings, pomoLog,
  projects, tasks }`), held in `useState` in the top-level `LordOfMyLife`
  component and passed down as `data` / `setData` props. There is no
  Redux/Context; don't introduce a state library for this app's size.
- **Every write must use the updater form — `setData((prev) => ({ ...prev, … }))`,
  never `setData({ ...data, … })`.** `data` is the value captured when the row
  last rendered. Two edits landing before React commits a re-render both build
  from that same snapshot, and the second silently discards the first: check
  four tasks off quickly and three come back unticked. It is not a sync bug and
  it happens signed out. Derive from `prev` inside the callback too — a `const`
  computed from `data` above the call carries the stale snapshot in with it.
  Where an id or trimmed string is needed, compute it *before* the callback and
  close over it, so the updater stays pure and re-running it can't mint a second
  id.
- **Persistence**: `loadData()` / `saveData()` read/write `localStorage` under
  key `lordofmylife:data`, debounced 500ms after `data` changes. No export/
  import — removed as unnecessary once cloud sync existed.
- **Six views**, switched by the `view` tab in the header, all reading from
  the same `data`:
  - `CalendarView` — a week of one-off events with the session plan drawn over
    it. See "Calendar" below.
  - `GanttView` / `ProjectGantt` — projects → sections → phases, rendered on a
    week-resolution grid. Weeks are the grid's *resolution* only; columns are
    labelled with the date each week starts (`colLabel`), not week numbers.
    This is unrelated to the "current week" concept that used to gate
    Work/Session. See "Gantt sections" below.
  - `WorkView` / `PersonalView` — both are one-line wrappers around
    `TaskGroupView`, which renders every category in a `group` ("work" or
    "personal"). They were near-identical copies; don't fork them again.
    No week scoping: a task persists until checked off or deleted. Each
    category renders its own task list *and* its own `AddTaskRow`.
    See "Categories" below.
  - `SessionView` (was "Focus") — pomodoro timer plus a queue of tasks to work
    through. Completing a work session increments `pomoLog[today]` and the
    active task's `done` count. See "Session queue" below.
  - `BudgetView` — see "Budget" below.
- **`TaskRow`/`AddTaskRow`/`toggleTask`/`editTask`** (above `WorkView` in the
  file) are shared between `WorkView` and `PersonalView` — keep task-row
  rendering, the add-task form, and the check/uncheck/edit logic in these
  rather than re-forking them per view. `TaskRow`'s pencil icon switches the
  row into an inline edit form (title always; minutes/due date too, unless
  the task has subtasks — see "Subtasks" below). `editTask()` recomputes
  `est` from the edited minutes and clamps `done` so it never exceeds it.
- **A task row is three flex items, not ten** — `.taskmain` (checkbox + title),
  `.taskmeta` (tags, length, dots, buttons), and the row wraps between them.
  `.qrow` in Session is the same shape (`.qmain`/`.qmeta`). Two rules make it
  work, and both were got wrong first:
  - The title's `flex-basis` is **`auto`**, so its base size is its own text
    width and the row breaks only when the title genuinely wants the room. With
    every control a separate `flex:none` sibling, all the shrink came out of the
    title — it was squeezed to about 110px in a 480px column, wrapped into a
    four-line ribbon, and its longest word spilled out from under it. A fixed
    percentage basis fixes that but can't tell a long title from a short one and
    drops the meta under "Email Sam" too.
  - **The checkbox is inside `.taskmain`, not a sibling of it.** On its own it is
    an ordinary flex item, so a title a hair too wide to sit beside it wrapped to
    the next line and stranded the checkbox alone on the first.
  - `.tasktitle` also carries `overflow-wrap:break-word` — `anywhere` would let
    ordinary titles hyphenate at random, `break-word` only splits a word that
    cannot fit its line at all.
  - The fantasy burn/heal lifts `.taskrow.burning > *` above its `::before`
    cover; those direct children are now the two wrappers, which lifts their
    subtrees with them, so the effect is unaffected.

## Data model quick reference

```
data = {
  settings: { work, short, long, breaks,  // pomodoro minutes; breaks:false runs them back to back
              timerMode,                  // "task" sizes each focus session to the next task
              tabs, textSize, fantasyFont, clock24, sounds,    // the gear, see "Settings"
              picker },                   // "grid": Session's section pickers as tiles
  pomoLog:  { "YYYY-MM-DD": count },      // completed work sessions per day
  sessionQueue: [taskId],                // tasks lined up in the Session tab
  pushedOff: { qid: epochMs },           // queue entries set aside until then, see "Session queue"
  guests: [{ id, name, tasks: [{ id, title, minutes, est, done, checked }] }],
  categories: [{ id, name, color, group: "work" | "personal" }],
  events: [{ id, title, date: "YYYY-MM-DD", start: "HH:MM", end: "HH:MM", cat? }],
  ignoredEvents: [eventId],                // events told not to block the plan
  seededRecurring: true,                 // one-time flag, see "Recurring tasks" below
  lastRollover: "YYYY-MM-DD",            // last daily sweep, see "Daily rollover" below
  archive: [task],                       // completed tasks, subtasks still attached
  projects: [{ id, name, color,
                phases: [{ id, name, start, end, done }],
                sections?: [{ id, name, color,
                              phases: [{ id, name, start, end, done }] }] }],
  tasks: [{ id, title, cat, minutes, est, done, checked, oneOnOne, dueDate,
            recurring, seedKey, completedDate, subtasks?, sectionId? }],
  budget: { monthlyIncome, seededIncome,
            categories: [{ id, name, type: "fixed" | "budget" | "income", budget?, color?,
              items: [{ id, name, amount, date }],
              presets?: [{ id, name, amount }] }] },
}
```

`cat` is one of `WORK_CATS` ids (`research` / `fellowships` / `classwork` /
`ta`) or `PERSONAL_CATS` ids (`exercise` / `music` / `other`). `minutes` is
what the user typed when adding the task; `est` is `estFor(minutes,
data.settings.work)` (near `fmtMoney`, top of file) — sessions are assumed
to be `data.settings.work` minutes long, **not** a hardcoded 25. `est` is
recomputed (not just derived at creation) any time `minutes` changes *or*
`settings.work` itself changes — see `recomputeSessions()` right below
`estFor`, called from `SessionView`'s `setDur` whenever the user edits the
focus-length field, so every task's dot count stays correct for whatever
session length is currently configured rather than freezing at whatever it
was when the task was created. `minutes` itself is kept for display/editing;
nothing re-derives it from `est`. `done` counts completed sessions against
`est`, clamped down whenever `est` shrinks so it can never exceed it.
`dueDate` is `"YYYY-MM-DD" | null`, optional, set from `AddTaskRow`'s date
input — see "Due dates" below. `recurring`/`seedKey`/`completedDate` only
matter for the built-in Exercise habits — see below.

Tasks created before this redesign may still have a stale `week` field or an
old `cat` (`writing`/`admin`/`personal`) — those are simply harmless dead
data; nothing reads `week` anymore, and a task whose `cat` doesn't match a
current category just won't render anywhere until deleted. There's no
migration step for this; it wasn't worth building for a single-user local app.

## Categories

The sections tasks are filed under (Research, Fellowships, … Exercise, Music, …)
**live in `data.categories`, not in code** — the user can add their own from the
bottom of Work or Personal.

- `CAT_SEED` is only the starting point. `ensureCatSeed()` copies it into
  `data.categories` once, same one-time pattern as `ensureBudgetSeed`. **Never
  read `CAT_SEED` directly** outside seeding — use `allCats(data)` or
  `catsIn(data, group)`, or a user-made category will silently not exist as far
  as your code is concerned.
- `catColorFor(cats, catId)` takes the *list*, not `data`, because
  `DeadlinesGantt` only receives tasks. Callers pass `allCats(data)`.
- New ids are slugified from the name (`"LomL Dev"` → `loml-dev`) rather than
  random, since the AI assistant sees and writes them. `catIdFor` appends a
  short uid only on collision.
- **A category can only be deleted while it holds no tasks** — the ✕ in its
  header simply isn't rendered otherwise. Deleting one with tasks would strand
  them: nothing renders a task whose `cat` matches no category (which is also
  what already happens to tasks left over from the pre-redesign category names).
  Emptying it is what the edit form's section picker is for; before that existed
  the only ways out were deleting the tasks or finishing them, and a section you
  no longer wanted with work still in it was a dead end.
- Colors cycle through `CAT_COLORS`, which are `var(--…)` tokens so they follow
  the theme. Note this is the opposite constraint from Gantt section colors,
  which must stay hex literals because they get an alpha suffix.
- **Dragging is pointer events, not HTML5 drag-and-drop** — `beginPointerDrag`
  and `dragHandlers` (above `TaskRow`), shared by `TaskRow`, `QueueRow` and the
  section headers. **iOS does not implement HTML5 drag at all**: on an iPad a
  press-and-drag on a task selected its text and the row never moved, which is
  what this replaced. Don't reintroduce `draggable` — one path covers mouse, pen
  and touch.
  - **The opening move differs by input, and has to.** A mouse that is moving is
    not also scrolling, so `SLOP` px of travel means "drag". A finger usually
    *is* scrolling, so a drag is asked for with a press and hold (`HOLD_MS`), and
    a finger that slides before the hold elapses is left alone. `mouseSlop:false`
    opts a mouse out of the threshold where a plain click is already meaningful —
    the calendar, where clicking blocks out an hour.
  - **`touchmove` is cancelled once a hold is granted.** A pointer listener
    cannot stop a scroll; only a non-passive touch listener can.
  - **The drop target is resolved from the pointer** (`dropUnder` →
    `elementsFromPoint`), since there are no dragover events to hang it on.
    Each kind of drag reads **its own attribute** — `data-rowdrag` for rows,
    `data-catdrag` for sections — or a section dropped on another section's body
    finds one of the task rows sitting on top of it and goes nowhere.
  - **The thing under the pointer is our own floating clone** (`makeDragImage`),
    positioned `fixed` and moved by hand. It must be parked *inside* the `.fw`
    root or it falls outside every theme-scoped rule and renders in the wrong
    palette — and because the text-size setting puts a `zoom` on that root, which
    scales what top/left mean for a fixed child, the pointer position is divided
    by it.
  - **The click that follows a drag is swallowed.** A press that never moved
    still ends in a click, and a click on a queue row completes the task — so
    holding one to pick it up and putting it back down ticked it off.
  - `moveTask` and `moveCat` both no-op on an id of the wrong kind, which is what
    makes a cross-type drop harmless rather than something the drag has to
    prevent.
  - **The drop is a gap, not a line.** The dragged row is taken out of the list
    (`display:none`) and a dashed `DropSlot` opens where it will land, holding a
    ghost of its title — an edge said *where* but never *what*, and a faded row
    left in place meant two of it on screen. The slot carries the id of the row
    it opened beside, because letting go *on* the gap is the obvious thing to do
    and resolved to no target before that.
  - **Dragging into the top or bottom of the window scrolls it** (`edgeScroller`),
    ramping with how far into the band the pointer is, or a list taller than the
    screen cannot be reordered at all. Its tick re-resolves the drop target: the
    pointer can sit perfectly still while the page moves underneath it.
  - **`useListDrag` holds the per-list half** — what is carried, what it hovers,
    and which side the gap goes. Tasks, the session queue and a task's subtasks
    all reorder, and they were three copies of this. `order(id)` returns the ids
    the dragged row may move among, which is what makes a task dropped on another
    category's row — or a subtask dropped on another task's — no gap and no move.
- **Tasks are reorderable by dragging the row.** `moveTask` uses the same
  shuffle-and-write-back as `moveCat`, over one category's slots in the flat
  `tasks` array. **Dropping onto a row in a different category is ignored** —
  a drag reorders, it never refiles a task.
- **Refiling is the edit form's job instead** (`TaskRow`'s pencil → the "in"
  picker). It lists *every* category rather than this view's, in Work/Personal
  `<optgroup>`s — a task filed under Work can turn out to be personal, and the
  group labels are what warn you the row is about to leave the tab you are
  looking at. Two things follow from `cat` being independent of everything else
  in the patch: a task **with subtasks** can still be refiled even though it
  sends no minutes/dueDate, so `patch.minutes === undefined` in `editTask` means
  "leave the timings alone", **not** "title only"; and nothing else has to move,
  since subtasks live on the task and `sectionId` (the Gantt grouping) is a
  separate field that a refile deliberately doesn't touch. The whole row is the handle rather
  than a grip, since a grip on every task row would be a lot of furniture; the
  `editing` branch returns before the drag props are applied, so an open edit
  form is never draggable.
- **A task queued in the Session tab shows a `.tagsess` pill** in Work/Personal,
  driven by `data.sessionQueue`. `sessionEmoji` is threaded down for it, the
  same prop the Session tab already takes.
- **Sections are reorderable by dragging their header.** `moveCat` shuffles the
  ids within one group, then writes them back into the slots that group already
  occupies in the flat `categories` array — so reordering Work can never disturb
  Personal. The dragged id lives in a **ref**, not state: the drop handler reads
  it synchronously and must not depend on a re-render having landed between
  `dragstart` and `drop`. `dragId` state exists only to fade the dragged block.
  Only the header carries `draggable`; making the whole block draggable fights
  with selecting text in the add-task inputs inside it.
- **The AI's `cat` argument is a plain `z.string()`, not an enum** — an enum
  would freeze the category list into the tool schema at build time. Instead
  `list_tasks` returns the current categories alongside the tasks, and
  `runPlannerTool` rejects an unknown id with a message naming the valid ones.

## Recurring tasks (Exercise habits)

`RECURRING_SEEDS` (Stretching, 20 push-ups, 20 sit-ups, 20 pull-ups, Hand
Stand) are fixed daily habits that live under Personal → Exercise and reopen
themselves the day after they're checked off.

- **Seeding**: `sampleData()` includes them for brand-new installs. For
  existing users, `ensureRecurringSeeds(data)` runs once (checked via the
  root-level `data.seededRecurring` flag) to backfill them without touching
  anything the user already has. It matches on `seedKey`, not title, and
  never re-adds one the user deleted on purpose — deleting is permanent.
- **Reopening**: `toggleTask()` (shared by `WorkView`/`PersonalView`) stamps
  `completedDate` with today's date whenever a task is checked.
  `resetRecurringTasks(data)` clears `checked`/`done`/`completedDate` on any
  `recurring` task whose `completedDate` isn't today. It runs on load and
  again on `visibilitychange`/`focus`/a 5-minute interval in `LordOfMyLife`,
  so a task reopens whether the app was closed overnight or just left running
  through midnight.
- If you add more recurring tasks, add them to `RECURRING_SEEDS` (each needs
  a unique `key`) — don't hand-roll a one-off task with `recurring: true`
  outside that list, or it won't survive `ensureRecurringSeeds`'s dedup logic
  on a fresh install.

## Calendar

A week grid (`CalendarView`) of one-off events, plus a collapsible left panel
(`CalendarPanel`) showing today when you're on any other tab. Repeating events
are deliberately not built yet.

- **`CalendarDay` is the one column implementation**, shared by both: the week
  view renders seven, the panel renders one. Same hour bars, same now line, same
  event and plan geometry (`placeIn`, `CAL_HOURS`), so the two can't drift apart.
  The panel passes `compact` to drop the category label.
- **The panel blocks out time too**, with its own `useCalDrag` and its own
  `naming` state. It used to be read-only, which was a choice rather than a
  limit — and the wrong half of one, since the panel is what is open while the
  day is actually being planned. Its naming row is separate (`.calnamebar`,
  stacked) because the panel is 220–480px wide and the week view's one-line row
  does not fit in that.
- **The grid is dragged, not just clicked** (`useCalDrag`, above `CalendarDay`).
  One gesture at a time: drag empty space to size a new event, drag an event to
  move it to another time or day, drag either edge (`.calresize`) to change its
  length. Everything snaps to `CAL_SNAP` (15 minutes). Points that matter:
  - It runs on `beginPointerDrag` like the row drags, so it works with a finger.
    **A mouse still begins on the press** (`mouseSlop: false`) because a plain
    click here means something — it blocks out an hour — while a finger has to
    press and hold, or scrolling the week would scrawl events across it. The
    gesture is only `put` once the hold is granted; until then there is nothing
    to draw.
  - **The window listeners are attached inside the pointerdown**, not by an
    effect keyed on the gesture. A passive effect runs after the commit that
    starts the drag, and everything the pointer does in that gap is lost — a
    quick click releases before the release listener exists and never opens the
    naming row at all. They go on `window` rather than the column so a pointer
    that outruns the grid keeps the drag, the same reasoning as the panel resize
    handles.
  - **The mouseup position is applied, not just the last mousemove.** A fast drag
    whose final mousemove lagged the release otherwise lands short of where it
    was let go; `advance()` is shared by both handlers so they can't disagree.
  - The pointer is resolved against **whichever column it is actually over**
    (`pointAt` → `data-day` via `elementsFromPoint`), which is the whole of what
    makes an event draggable sideways onto another day. Ratios are taken from
    `getBoundingClientRect`, so the root's `zoom` cancels out.
  - **The live gesture lives in a ref as well as state.** The listeners read it
    synchronously and must not depend on a re-render having landed since the last
    mousemove — same rule as the task and section drags.
  - Dragging out a slot **creates nothing**; it hands a range to `CalendarView`,
    which draws it as a `.caldraft` block and swaps the add-row for a naming row.
    A popover anchored to the block would be clipped: `.calcard` and `.calgrid`
    both establish overflow, and a day column is too narrow to hold one anyway.
  - Resize grips are only drawn on a block of 30 minutes or more — on a shorter
    one the two 6px strips would cover the whole of it and leave nothing to grab
    to move it. Google's events get no handlers at all; they aren't ours to edit.
  - The grips are `.calresize`, **not `.calgrip`** — that name is already the
    calendar panel's width handle, whose rule comes later in `CSS` and silently
    won, leaving both strips full height and pinned to the right edge.
- **Consecutive sessions of one task draw as a single block** (`mergePlan`, above
  `CalendarDay`). Four sittings otherwise produced four ~18px slivers with a gap
  between each, which is unreadable and says nothing the one span doesn't. The
  short break between two sessions of the same task is absorbed into the block; a
  long break and a booked event are real interruptions and still split it. This
  is a **drawing decision only** — the Session list, the block counts and the
  finish time all keep reading the plan as `planSession` laid it down, and
  `mergePlan` copies rather than mutating the blocks they share.
- **Planned work that lands on top of a booking is drawn over it, not instead of
  it** (`.calplan.over`). This is only reachable once an event has been dismissed
  from the session, since the plan otherwise steps around everything booked. The
  block covers the right of the event rather than the whole of it, so the event's
  left-aligned title stays readable underneath, and it needs an opaque ground of
  its own (a gradient layer over `var(--paper)`) or the event shows through the
  tint.
- **Google Calendar is read-only and pulled, not stored.** `electron/gcal.cjs`
  owns the OAuth (Authorization Code + PKCE, loopback redirect on 127.0.0.1) and
  the fetching; `src/gcal.js` is the renderer seam and does the only conversion
  from Google's RFC3339 instants to the planner's local wall-clock shape.
  Points that matter:
  - Pulled events live in `useGoogleCalendar` **component state, never in
    `data`** — they mirror someone else's system, so persisting them would bloat
    the synced row and go stale. They're merged with `data.events` into
    `allEvents` purely for display and planning.
  - **Polled, not pushed** (on focus and every 5 minutes). Google's push
    notifications need a public HTTPS endpoint to receive webhooks, which a
    desktop app doesn't have.
  - The fetch is a **window** (`timeMin`/`timeMax`) with `singleEvents=true`
    rather than a sync token. That expansion is what makes a recurring Google
    meeting appear correctly even though this app's own events have no repeats.
  - **All-day events don't block time**: they're flagged `allDay` and filtered
    out before `planSession`, so a multi-day conference doesn't consume the
    whole scheduling window. They render as chips instead.
  - **Both ways a grant can die clear the stored token**, so `status()` never
    claims a connection that can't fetch: a 401 from the Calendar API, and an
    `invalid_grant` from the refresh call. The second one matters because Google
    expires refresh tokens after 7 days while the OAuth client is still in
    *Testing* publishing status. Any *other* token error is rethrown untouched —
    a transient 500 must not log the user out. `tokenRequest` carries Google's
    machine-readable `error` on `err.code` precisely so that check doesn't have
    to match on prose.
  - The refresh token is encrypted with Electron `safeStorage` in `userData`. If
    the platform has no encryption available it simply isn't persisted — it is
    never written as plaintext.
  - Google events have no delete button; removing one here would be a lie.
  - `VITE_GOOGLE_CLIENT_ID` ships in the build and is **not** a secret — PKCE is
    what protects the exchange. `VITE_GOOGLE_CLIENT_SECRET` isn't really one
    either — Google documents the desktop client's secret as non-confidential —
    but it is **required**: without it the token exchange fails with
    "client_secret is missing". `explain()` catches exactly that case, and only
    when no secret was sent, so a genuinely wrong secret still reports as itself.
- **The two views draw an hour at different heights** (`HOUR_PX`): 44px in the
  week grid, which has seven columns to fit, and 72px in the Today panel, which
  is one column and spends the room on height so short items keep their names.
  The panel publishes it as `--hourpx`, which `.calslot` and `.calhour` read, and
  `CalendarDay` derives its cut-offs from the same number in pixels, never in
  minutes. Both views run from `DAY_START` (7am) to midnight; drags stop at
  `EDIT_END` (11:45pm), because an end of 24:00 is stored as `"00:00"` — before
  the start.
- **A planned block too short for a line of text is `.tiny`** (under 22px): smaller
  type set tight to the top, and a 14px floor so even a five-minute item has a
  sliver tall enough to label.
- **A short event lays out as a row, not a stack.** In the week grid a 15-minute
  booking is 11px and a single title line is already 14px before padding —
  stacked, both lines were clipped to an unreadable smear. Below 31px (the height
  two lines need) the title and the length sit side by side on one line instead.
  - Such a block shows **its duration, not its span**: "09:00-09:10" takes two
    thirds of a day column and leaves four characters for the name, while the
    start time is already what the block's position says. Measured, this took the
    title from 23px to 69px. The full range stays in the hover tooltip.
  - `.caleventtitle` and `.caleventtime` are both `flex:none` and `nowrap`.
    Without that a long meta line wrapped inside the flex column and squeezed the
    title to four pixels — an event rendered with no visible name at all.
- **An event's `cat` is optional and comes from `data.categories`** — the add
  row's picker is built from `catsIn(data, group)`, so user-made sections like
  Quals or LomL Dev appear without any further wiring. The category is what
  colours the event; uncategorised ones fall back to `var(--slate)`.

- **Events are wall-clock, not instants**: `{ date: "YYYY-MM-DD", start: "HH:MM" }`,
  same reasoning as `dateKey` — storing a UTC timestamp would drift a 9am
  meeting onto the wrong day for anyone west of UTC. `atTime(date, time)` is the
  only place they become a `Date`.
- **`planSession(tasks, events, settings, cycle, from)` is the single source of
  truth for when work happens.** It walks the queue forward from `from`, laying
  down one block per remaining pomodoro and stepping the cursor past any event
  that would overlap. It returns ordered absolute blocks —
  `{ type: "task" | "break" | "event" }` — and an `"event"` block appears
  wherever the plan had to wait. The week grid draws it, the left panel's agenda
  reads it, the Session list derives its event dividers from it, and "Finish at"
  is just the end of the last block. Don't recompute any of that separately.
- **A block is as long as the work actually left, capped at one focus length** —
  not always a whole session. A ten-minute task occupies ten minutes on the
  timeline, which keeps the drawn plan and the finish time telling one story.
- **An event can be dismissed from the session** (the ✕ on its row), which adds
  its id to `data.ignoredEvents` and stops it pushing the plan around — plenty of
  calendar entries aren't really time you can't work in. A list of ids rather
  than a flag on the event, because pulled Google events live in component state
  and have nothing to hang a flag on. Dismissing deletes nothing, and the session
  footer offers a restore while anything is ignored.
- `PLAN_CAP` bounds the output; a queue long enough to run for days would
  otherwise lay out forever.
- **The Session list distinguishes two cases, and conflating them reads as a
  bug**: an event *before* a task's first session means the whole task happens
  afterwards (divider above the row, "everything below is after this"), while an
  event landing *between* its sessions means the task is interrupted and only
  finishes afterwards (indented note below the row). `blockers` in `SessionView`
  tracks which tasks have already started to tell them apart.
- `place()` returns `null` for anything wholly outside the drawn window
  (`DAY_START`/`DAY_END`), so a plan running past midnight doesn't stack
  negative-height blocks at the bottom edge.
- The left panel mirrors the assistant panel's mechanics exactly — `--calw` on
  the `.fw` root feeding both the panel width and the root's `padding-left`,
  window-level drag listeners, persisted to `lordofmylife:calwidth`. It's hidden
  on the Calendar tab itself, since the full grid is right there. It scrolls to
  put the current hour in view on open rather than starting at `DAY_START`.

## Session queue

`SessionView` is styled after pomofocus.io: a mode-tabbed card (Pomodoro /
Short Break / Long Break) with big digits, a START button, and a thin progress
bar across the top of the card. **There is no timer ring anymore** — if you're
looking for the old `.timerring` SVG, it was replaced by `.pomoprog`.

- **The clock itself lives in `LordOfMyLife`, not `SessionView`** — see
  `usePomodoro`. Held inside the view, both the state and the `setInterval` died
  the moment you switched tabs, so a running session reset itself. Anything else
  that has to outlive a tab switch belongs up there too.
- `onComplete` reads the queue from `dataRef` at the moment it fires, so a
  session credits whatever task is active when it *ends*, not when it started.
- **The end-of-timer sound is theme-conditional**, the same pattern as
  `sessionEmoji` and `assistantLabel`: `chime()` is dark's two-note ding,
  `shimmer()` is fantasy's — a fifth-and-octave stack entering in sequence with
  long decays, so it rings rather than beeps. `endSound(theme)` picks between
  them. `usePomodoro` reads the theme and the breaks setting through **refs**,
  because `onComplete` lives inside an interval created when `running` flipped,
  and anything closed over there is as old as the session.
- **`tone()` resumes the AudioContext if it's suspended.** One constructed before
  the first user gesture starts suspended and stays that way silently, losing
  every later sound.
- **Breaks are optional** (`settings.breaks`), read through `breaksOn(settings)`
  / `takesBreaks(data)` as "not explicitly false", so data predating the setting
  keeps taking them with no migration. With breaks off the timer re-arms straight
  to another focus session, `planSession` lays no break blocks, and
  `sessionStats` adds no break minutes. The short/long inputs hide.
- **Each queue row shows how long it still needs** (`.qlen`, `fmtDur`), which is
  `minutesLeft` — the same real-minutes reading the finish time uses, so a task
  half done shows half its length. It deliberately does **not** show the sessions
  count: beside the subtask fraction that read as a second, contradictory
  fraction, and how many pomodoros the time divides into is the timer's business.
- **A task can be edited from its session row**, through the same `TaskEditForm`
  the Work/Personal row uses — one task shown in two places must not grow two
  different forms. A queued *subtask* edits the subtask itself and loses the
  section picker, since a subtask lives on its task and has nowhere to go.
- **Push-off sits in the gutter beside the row** (`.qpushbtn`, absolutely
  positioned off `.qrow`), shown only for the row under the pointer: setting
  something aside is rarer than the rest of the row's controls, and a queue of
  twenty otherwise showed twenty arrows. Below 640px there is no gutter to hang
  it in and it rejoins the row; on a touch screen there is no hover to reveal it
  with, so it stays visible.
- **An entry can be pushed off** (↷ on its row → 2 hours from now, or tomorrow).
  `data.pushedOff` is `{ qid: epoch ms it comes back }`, read through
  `isPushed`/`liveQueueIds`. Points that matter:
  - **The entry stays in `sessionQueue`, in its place.** Pushing only hides it
    from everything that plans, times or credits work, so it returns to where it
    was and needs nothing to wake it: an expired entry simply reads as not pushed
    the next time `now` ticks. The daily sweep (`archiveFinished`) is the only
    thing that clears old entries.
  - An **instant**, not wall-clock like events — "in two hours" means two hours.
    "Tomorrow" is the coming local midnight.
  - **Every live reader of the queue must go through `liveQueueIds`**: the plan
    and room (`roomQueue`, keyed on the joined live ids so the minute tick
    doesn't hand them a fresh array), `SessionView`'s entries and stats, and
    `usePomodoro`'s crediting. That last one read the raw queue before this and
    would have credited a pushed task.
  - Pushed rows render in a dimmed, dashed, stepped-in "Pushed off" group below
    the footer, with no row click — completing something you set aside by
    brushing past it would be a trap. "Bring back" deletes the entry.
- **The timer can be sized to the task instead of the focus setting**
  (`settings.timerMode: "task"`, read by `taskTimed`; the "timer = task length"
  toggle at the bottom). A focus session then runs exactly as long as the next
  live entry with work left (`nextTimedEntry`).
  - **`usePomodoro` tracks what it armed** — `armed: { secs, qid }`, exposed as
    `total` and `timedQid`. Completion credits *that* entry, not whatever is
    first when the countdown ends, because the length and the credit have to be
    about the same task. It credits `done = est` (it ran the task's whole
    remaining length), the same rule as the task timer; subtasks still get
    nothing.
  - **The just-finished entry is skipped when re-arming** (`skipRef`), until the
    next work session starts. A task with subtasks, or a queued subtask, still
    has minutes left after crediting, and without the skip the timer hands the
    same task straight back while it waits to be ticked off.
  - **An untouched countdown follows the queue**: an effect re-arms it whenever
    the next task changes — reorder, add, tick off, push, bring back — but only
    while it sits stopped at exactly its armed length. A paused, part-run
    session is left alone.
  - Always set the countdown through `arm`/`rearm`, never `setLeft` directly, or
    `total` goes stale and the progress bar and room payload measure against the
    wrong length. `setDur` re-arms for this reason.
  - `planSession` and `sessionStats` read the mode off `settings` too: one block
    per task at its full length, and `remaining` counts tasks. The footer says
    "Tasks n/m" instead of "Sessions", and the focus field hides — it still sizes
    each task's session count, but it isn't the timer's length.
- **Timer completion posts a desktop notification** (`notify`). Electron grants
  the permission without prompting; a browser asks, and `askNotifyPermission()`
  is called from Start rather than on load so the prompt is tied to an action.
  `notify` silently does nothing when permission isn't granted. Its `tag` names
  the *kind* of notification — one per kind replaces rather than stacks, so the
  day's reminder can't bury the timer's.
- **A single task can be timed on its own**, without the pomodoro — `useTaskTimer`
  plus the fixed-corner `TaskTimer` card, started by the ⏱ on any queue row. It
  is a second, independent clock, not a mode of the first: starting one doesn't
  touch the other, and the two are alternatives only by choice.
  - It lives in `LordOfMyLife` beside `usePomodoro` for the same reason — inside
    a view, both the state and the interval die on a tab switch — and the card is
    `position:fixed` precisely so you can start it and go and work on another tab.
    It clears the assistant panel through `--aiw`, the same as the page body.
  - **The length is simply `minutesLeft` of the task**, so there is nothing to
    configure. Finishing naturally credits `done = est`: the timer ran the task's
    whole remaining length, so its sessions are accounted for. Stopping early
    credits nothing, and a queued **subtask** is credited nothing either way —
    it's ticked off by hand everywhere else and isn't a pomodoro, the same rule
    `usePomodoro`'s `onComplete` follows.
  - **Nothing is written to `pomoLog`** — it isn't a pomodoro and shouldn't move
    the day's count.
  - The card is left standing at `00:00` rather than cleared, or a timer that ran
    out while you were on another tab would leave no trace that it had.
  - **A subtask can be timed on its own** from the expanded list of a task
    queued whole — the ⏱ on each open `SubtaskRow`, which only Session passes
    (`onTimer`). `timeSubtask` resolves `taskId::subId` through `resolveQueued`
    even though that id isn't in the queue, so the timer gets exactly the entry
    shape a subtask queued on its own would: its length is the subtask's minutes
    and finishing credits nothing.
- `QueueRow` renders its subtask list as a **sibling** of `.qrow`, never a
  child: the row's own click completes the task, so nesting them would mean
  ticking a subtask also ticked off its parent. Its buttons stop propagation
  for the same reason.
- **`data.sessionQueue` is a list of *ids*, not tasks.** The tasks live in
  `data.tasks` as always; the queue only references them. That's what makes
  checking a task off in Session the same edit as checking it off in Work — it
  routes through the same `toggleTask` / `toggleAllSubtasks` helpers, fires the
  same particle burst, and stamps `completedDate` the same way.
- **An entry is either `taskId` or `taskId::subId`** — a single subtask can be
  queued on its own. Keeping it a flat list of opaque strings is deliberate:
  saved queues, the drag reorder, the room presence payload and the stale-id
  filter all carry on unchanged, so there's no migration. `resolveQueued` /
  `queueItems` (below `minutesLeft`) turn ids into `{ qid, task, sub, item }`;
  `qidTask` recovers the task id, `qidFor` builds one. **Read the queue through
  `queueItems`, never by looking ids up in `data.tasks` directly**, or a queued
  subtask resolves to nothing.
  - A queued subtask's `item` is shaped like *a task whose only subtask is that
    one* (`subtasks: [sub]`). That's what makes `minutesLeft` measure it in real
    minutes instead of rounding it up to a whole pomodoro.
  - **The timer never credits `done` on a queued subtask.** Subtasks are ticked
    off by hand everywhere else in the app; a pomodoro ending just logs to
    `pomoLog`. `usePomodoro`'s `onComplete` checks `active.sub` for this.
  - A task and its own subtasks can never both be queued — `QueuePicker` drops
    the task from the list once it's queued whole, and hides "Add the whole task
    instead" once any subtask of it is queued. Both guards exist because the
    queue would otherwise count that time twice.
- Read it as `data.sessionQueue || []` — it's optional, so existing saved data
  needs no migration. Ids whose task was deleted elsewhere are dropped on read
  (`.filter(Boolean)`) rather than cleaned up in storage.
- **The active task is simply the first unchecked task in the queue** — that's
  what "#1" above the list refers to, and what a finished work session credits.
  `taskRef` is synced to it by an effect so a session that started under one
  task credits whatever is active when it *ends*.
- Queue rows are draggable too (`moveInQueue`), which also changes *which task
  is active*, since active is just the first unchecked one.
- Clicking a queue row completes the task; the ✕ only removes it from the
  queue and leaves the task itself alone. Completed rows stay visible (struck
  through) so the session totals don't shrink as you work.
- **Footer totals come from `sessionStats(tasks, settings, cycle, now)`**, which
  is shared by your column and every guest column. It works from
  `minutesLeft(t)` rather than `done`: a task with subtasks reports the sum of
  its *unchecked* subtasks, so ticking a subtask moves the finish time. Counting
  `done` alone was a bug — `done` only counts finished pomodoros, and a subtask
  isn't one, so subtask progress changed nothing. "Finish at" walks the
  remaining sessions one at a time to add the break after each — including the
  long one every 4th — which is most of the difference over a full day. It's
  driven by the `now` prop, so it re-estimates as time passes.
  - **`remaining` counts blocks; the finish time counts minutes.** They answer
    different questions and must not be conflated. "Sessions 2/5" is a count of
    sittings, so it rounds up per item exactly as `planSession` lays blocks down
    — a pomodoro is never split between two pieces of work. The finish time is
    real minutes instead: a ten-minute task should move the estimate by ten
    minutes, not by a whole focus length.
  - **`minutesLeft` returns real minutes, not sessions times focus length.** For
    a task without subtasks it prorates the task's own `minutes` by how much of
    `est` is left, so a 50-minute task half done reports 25. Reading it as
    `est * work` put every short task out by the difference between its length
    and a full session. Tasks predating the `minutes` field fall back to the old
    session-based reading.
  - **`doneEst` is counted, not derived as `totalEst - remaining`**, so it stays
    right whatever rounding the items involve.
- **A shared room puts two people's sessions side by side over the network**
  (`useSessionRoom`, `PeerColumn`, `joinRoom` in `sync.js`). Key points:
  - **A room is a Supabase Realtime channel and nothing else** — no tables, no
    schema, no rows to clean up. It stops existing when the last person leaves,
    which is why joining needs no migration and costs no storage.
  - Everything rides on **presence**, not broadcast: each person's payload is
    their name, their queue and (for the host) the timer. A late joiner gets the
    whole state on their first `sync` without anyone re-sending it.
  - **The host owns the timer**; everyone else renders from it and their
    controls are hidden. Two people both able to start and pause would need
    conflict resolution for no real benefit. If no host is present, control
    falls back to local — that's the graceful degradation when a host leaves.
  - A running timer publishes an absolute **`endsAt`**, never a countdown, so
    each client derives the remaining seconds from its own clock and nothing
    drifts. A paused one publishes `left`. `total` rides along because the
    host's session lengths are theirs, not the viewer's.
  - The presence payload is republished on a **stable** subset of itself — the
    `endsAt`/`left` fields change every tick and would otherwise flood the
    channel.
  - **The room code and the host flag are persisted together** in
    `sessionStorage`. Persisting only the code meant a host who reloaded
    rejoined as a guest and the room silently lost its timer authority.
  - The display name defaults to the signed-in account but stays editable —
    two signed-out devices would otherwise both publish the same name.
- **Each column marks what the running pomodoro will do** (`SessionMark`):
  "this session" on the active task, or "finishes this session" when that
  pomodoro takes it to its last one.
- **Other people can share the session on one device** (`data.guests`,
  `GuestColumn`). Their tasks are typed in — a name and a length, no picker —
  and live on the guest, **never in `data.tasks`**: they aren't your work, so
  they must not appear in Work/Personal, on the Gantt, or to the assistant.
  The shape matches a task closely enough that `estFor`, `recomputeSessions`
  and `sessionStats` all apply unchanged. The pomodoro clock is shared; a
  guest's tasks are ticked off by hand rather than credited by the timer.
- `.focuswrap` widens to `.multi` only once a guest exists, so a solo session
  keeps its narrow centred column.
- **The Add Task picker (`QueuePicker`) is a drill-down**: Work/Personal →
  section → task → (if it has subtasks) its subtasks. It owns its own navigation
  state, so closing the panel resets it. A task with subtasks opens its subtask
  list rather than being added whole, since the usual intent there is to work
  through parts of it. Picking subtasks leaves the panel open — you normally take
  several, and each disappears as it's added; picking a whole task closes it.
  `onAdd` therefore only adds, and the picker decides when to call `onClose`.
- **Both pickers have a grid mode** (`settings.picker: "grid"`, read by
  `sectionGrid`). `CatGrid` shows every section of both groups at once as tiles
  tinted with the section's colour, so choosing one is a single click instead of
  a drill-down or two dropdowns. In `QueuePicker` it replaces the group and
  section levels — picking a tile sets both, and Back from a section returns to
  the grid rather than to a group step that no longer exists. In New Task it
  replaces both `<select>`s, and picking a tile sets `group` and `cat` together.
  The tint is `color-mix` over `--tile`, because section colours are `var()`
  tokens and can't take an alpha suffix. Grid mode lifts `.pickpanel`'s height
  cap (`.gridmode`), since avoiding a scroll is the point of it.
- **"✎ New Task" creates a task without leaving the Session tab**: title,
  minutes, group, category. `createTask` builds exactly what `TaskGroupView`'s
  `addTask` builds, so it's an ordinary task — it appears under its category in
  Work/Personal, is editable, takes subtasks, and carries the `.tagsess` pill.
  Points to keep:
  - The task and its `sessionQueue` entry are written in **one `setData`**. Two
    writes off the same `data` would discard the first, same trap as unlinking a
    section's tasks.
  - The category `<select>` is driven by `catsIn(data, draft.group)`, so changing
    the group repopulates it and user-made sections appear with no extra wiring.
    `draftCat` falls back to the group's first category rather than storing a
    default, which is what keeps a group switch from leaving a stale `cat` from
    the other group selected.
  - Group and category persist between consecutive adds (several new tasks
    usually share them) but reset when the tab unmounts. They're component
    state, deliberately not in `data` — a transient UI preference shouldn't sync.
  - Add is disabled with an empty title, and when the chosen group has no
    categories at all, which is the only way `draftCat` can be `""`.

## Gantt sections

A project can be split into named **sections** — e.g. a Fellowships project
holding NDSEG and GEM — each owning its own phases *and* its own tasks, drawn
as a tinted band across the full timeline so it reads as one block.

- `project.phases` is still the **ungrouped** list and renders above the
  sections. Projects created before sections existed have no `sections` key at
  all and render exactly as they always did; `sections` is read as
  `project.sections || []` everywhere. There's no migration.
- **One shared timeline.** The grid extent is computed from ungrouped phases,
  every section's phases, *and* every section task's due date together, so all
  of it lines up on the same columns. Don't compute a per-section grid.
- **Rows are assigned by a running counter** in `ProjectGantt` (`let row = 2`,
  row 1 being the date header): ungrouped phases, then per section a band, a
  label row, its phases, its tasks. The band is a `gridColumn: "1 / -1"` div
  spanning `1 + phases + tasks` rows at `z-index:1` — under the bars
  (`z-index:2`), over the grid lines. If you add anything to a section's
  render, update the band's span to match or the tint will end early.
- **Section colors come from `PROJ_COLORS` offset by one** so a section never
  lands on its parent project's color. They must stay hex literals — the band
  tint appends alpha (`${color}24`), which doesn't work on a `var(--…)` color.
- **A section task is a normal task**: it lives in `data.tasks`, carries a
  `cat`, and shows up under that category in Work/Personal like any other. The
  only extra field is `sectionId`. Deleting a section unlinks its tasks
  (`sectionId: null`) rather than deleting them — in one `setData`, since two
  calls off the same `data` would discard the first.
- **A section task requires a due date** (`SectionEditor` disables Add without
  one). It's placed on a timeline, so an undated task would have nowhere to
  sit. Tasks are not currently assignable to a section after creation.
- Column headers show the date each week starts, via `colLabel(d, prev)`,
  which drops the month when it hasn't changed: "Aug 10 / 17 / 24 / Sep 1".

## Due dates

Any task in Work or Personal can carry an optional `dueDate`, set via the
date input in `AddTaskRow`. Two places react to it, both driven by the same
`taskUrgency(t, now)` helper (near the date/week helpers, above `WORK_CATS`):

- `TaskRow` applies a `due-today`/`overdue` class to `.taskrow` for a gold
  glow (due today) or pulsing red glow (overdue) — see the matching CSS
  right after `.gbar.done`/`.taskrow.done`.
- `DeadlinesGantt` (in `GanttView`, above `ProjectGantt`) renders every task
  with a `dueDate` — from *either* Work or Personal — as a single-week
  marker on its own mini timeline, reusing the same week-snapping (`monday`)
  and grid math as `ProjectGantt`'s phases, and the same urgency classes on
  `.gbar`. It renders nothing if no task has a due date.

`taskUrgency` rules (never fires for a checked task or one with no `dueDate`):
- `dueDate` before today → `"overdue"` (pulsing red) — already missed.
- `dueDate` is today and local time is before 11pm → `"due-today"` (gold).
- `dueDate` is today and it's 11pm or later → `"overdue"` (pulsing red) —
  the day's basically over and it's still not done.
- `dueDate` in the future → no highlight.

This needs a live clock, not just render-time `new Date()`, so the 11pm
cutoff (and midnight rollover) actually appears while the app sits open.
`LordOfMyLife` keeps a `now` state ticking every 60s and passes it down to
`GanttView`/`WorkView`/`PersonalView` → `TaskRow`/`DeadlinesGantt`. If you add
another view that shows tasks with due dates, thread `now` through the same
way rather than reading `new Date()` inline (it won't update between ticks).

**`dateKey(d)` uses local calendar-day components, not `d.toISOString()`.**
UTC would roll a date over early for anyone west of UTC in the evening (e.g.
7pm Central is already after midnight UTC) — it silently broke same-day due
date comparisons, and would have done the same to the recurring-task and
`pomoLog` "today" checks. Don't reintroduce `toISOString()` for anything
that means "today" in the user's local time.

## The daily reminder

One notification a day, once the clock passes `settings.remindAt` (5pm by
default, `null` for off), naming anything dated today and still open. The effect
lives in `LordOfMyLife`, beside the rollover sweep.

- **Driven by the same minute tick the due-date glow uses**, so it arrives while
  the app sits open rather than only on a reload. It also fires on opening the
  app *after* the time — "these are due today and unfinished" is as true at seven
  as at five — which is the case that matters most, since nothing runs in the
  background and a closed app reminds nobody.
- **A subtask counts on its own.** `deriveFromSubtasks` gives a parent the
  *latest* of its subtask dates, so one due this afternoon under a task due
  Friday would otherwise never be mentioned. `dueToday` lists the subtasks when
  any are due, and the task itself otherwise, which is also what stops the same
  work being counted twice.
- **The "already reminded" stamp is per-device localStorage**
  (`lordofmylife:reminded`), deliberately not `data`. A reminder is about a
  machine you are sitting at; syncing it would mean whichever device happened to
  be open first silently used up everyone's reminder for the day.
- It is stamped **whether or not anything was due**, so adding a task at eight
  doesn't set the day's reminder off again a minute later.
- `askNotifyPermission()` rides the settings toggle's On button rather than
  running on load, for the same reason Start asks: a browser only grants the
  prompt off a gesture. Electron needs none of this.

## Daily rollover and the archive

`archiveFinished(data)` (right below `resetRecurringTasks`) runs once per day and
does two things: completed tasks move to `data.archive`, and anything already
done drops out of `data.sessionQueue`.

- **Gated on `data.lastRollover`, not on each task's `completedDate`.** Per-item
  dating fails twice: a cloud pull at noon would strip what you finished this
  morning, and a queued *subtask* stores no completion date, so there'd be
  nothing to test it against. Once a day, "still checked" is enough.
- `completedDate !== today` is still checked when archiving, for the app left
  running past midnight — the sweep fires minutes into the new day and must not
  take something ticked off just after it. A task with no date at all reads as
  older work, which is what backfills anything checked before this existed.
- **Only whole tasks archive, and they keep their subtasks.** A task with some
  subtasks ticked isn't itself `checked` (that's `deriveFromSubtasks`), so it
  stays put with its finished subtasks intact. Nothing archives a subtask alone.
- **Recurring habits are excluded by name, not by ordering.** `hydrate` does run
  `resetRecurringTasks` first, so they're already unchecked, but archiving one
  would silently delete the habit — worth the belt and braces.
- Called from `hydrate` (local load *and* cloud pull) and from the same
  visibilitychange/focus/5-minute effect in `LordOfMyLife` that reopens habits.
- **A completed *subtask* queued on its own also leaves the session.** It can't
  be day-gated for want of a date, so the once-a-day sweep is its only guard —
  the mild cost is that one ticked off in the minutes after midnight is dropped
  from the queue. The subtask itself is untouched either way.
- The archive is read through a collapsed "Archive" disclosure at the bottom of
  Work and Personal, filtered to that group's categories, newest first. **Reopen
  puts a task back unchecked, subtasks included** — restoring it as-completed
  would just archive it again at the next rollover. There's deliberately no
  delete-forever button; the archive is the safety net for an automatic action.
- Nothing prunes `data.archive`, so it grows with use and rides along in the
  synced row. A task record is small enough that this is fine for years; if it
  ever isn't, cap it here rather than at the call sites.

## Subtasks

Any task (Work or Personal) can be expanded — via the `▸`/`▾` toggle at the
right of `TaskRow`, not the `▸` count in the header — into a checklist of
`subtasks: [{ id, title, minutes, checked, dueDate }]`. Once a task has at
least one subtask, its own `minutes`, `est`, `dueDate`, and `checked` stop
being independently meaningful — they're recomputed by `deriveFromSubtasks()`
(above `updateSubtasks`, near `toggleTask`) every time the subtask list
changes: `minutes` is a plain sum, `dueDate` is the *latest* subtask due date
(you're not done until the last one lands), and `checked` is true only once
every subtask is checked.

- **Subtasks reorder by dragging**, in Work and in the session both —
  `moveSubtask`, through `updateSubtasks` like every other subtask write even
  though order changes nothing the parent derives, because the one route is what
  keeps the re-derive and the burst from being forgotten by the next thing added.
- **All subtask mutations go through `updateSubtasks(data, setData, taskId, fn, setBurst)`**,
  which applies `fn` to the task, re-derives it, and — if that derivation
  flips `checked` from false to true — stamps `completedDate` and fires the
  same particle-burst/sound as finishing a normal task. `addSubtask`/
  `toggleSubtask`/`delSubtask`/`editSubtask` are thin wrappers around it; add
  any future subtask operation the same way rather than mutating `tasks`
  directly, or the parent won't re-derive and the completion burst won't fire.
- `SubtaskRow` has its own inline edit form (pencil icon) covering title,
  minutes, and due date. Editing one re-derives the parent exactly like adding
  one does — that's what `editSubtask` going through `updateSubtasks` buys.
- The due-today/overdue glow is an **inset ring on the subtask row itself**, so
  `.subtaskrow` needs horizontal padding or the highlight sits right on top of
  the checkbox. `.submeta` wraps the "due …"/"N min" pair at one shared font
  size and a fixed min-width, so they line up down the column instead of
  drifting with each row's text.
- **The parent checkbox becomes a bulk toggle once subtasks exist** —
  `TaskRow` routes its `onClick` to `onToggleAll` instead of `onToggle`,
  which (`toggleAllSubtasks`) sets every subtask to the opposite of the
  parent's current `checked`. It no longer flips its own `checked` directly;
  that would immediately be overwritten by the next derive anyway.
- **The edit form hides the minutes/due-date fields when `t.subtasks.length > 0`**
  and `commit()` sends a title-only patch. `editTask()` checks for
  `patch.minutes === undefined` to tell "title-only" apart from "full edit"
  — don't send `minutes: undefined` from anywhere else, it'll be read as
  "leave minutes alone" rather than "clear it."
- Subtasks reuse `taskUrgency`/`fmtDue`/the due-today/overdue glow classes
  directly (`SubtaskRow`, right above `AddTaskRow`) since their shape
  (`dueDate`, `checked`) matches what those helpers expect — no parallel
  implementation needed.
- If all of a task's subtasks are deleted, `deriveFromSubtasks` leaves the
  parent's `minutes`/`est`/`dueDate`/`checked` at whatever they last derived
  to (there's no "revert to manual" step). Not worth solving until someone
  actually hits it on a single-user local app.

## Budget

Three category `type`s, rendered by the same `BudgetView` but treated
differently. **All the month's arithmetic is `budgetMath(budget, month)`**,
shared by `BudgetView` and the assistant's `get_budget_summary` so the two can't
disagree — don't recompute totals or Free anywhere else.

- **Sections are user-made too.** "+ New section" at the bottom (`AddBudgetSection`)
  asks for a name and a kind — Spending as fixed costs or a monthly budget (with
  a cap), or Income. Ids are slugged with `catIdFor`, the same as task sections;
  a new section stores its own `color`, picked as the least-used of
  `BUDGET_COLORS`. The seeded ones predate that and fall back to
  `BUDGET_CAT_META`, so always read colour through `budgetColor(c)`.
  - Like task sections, **only an empty section can be deleted** (the ✕ appears
    on hover), and **Free never can** — it is computed from all the others.
  - Every `"budget"` section other than Free has an editable cap, not just Food.
- **`"income"`** (External income) — money earned this month on top of salary,
  dated like purchases and counted for the current month only. It **adds to what
  is available**, so it is Free that grows: the donut's total and every
  percentage are measured against `available` = salary + this month's earnings.
  `ensureBudgetSeed` backfills the section once, behind `budget.seededIncome`,
  so deleting it on purpose doesn't bring it back.

- **`"fixed"`** (Housing, Loans, Investments, Monthly Fees) — the category's
  `items` *are* the budget; there's no separate target to compare against.
  `catTotal()` just sums `items` unconditionally, no date filtering. The user
  can add/edit/delete line items (rent changes, a new subscription, etc.) via
  the same `AddBudgetItemRow`/`BudgetRow` pieces used everywhere else in
  Budget. `BudgetRow`'s name/amount are live `<input>`s, not static text —
  `onUpdate(patch)` calls `updateItem()` in `BudgetView`. The amount input
  buffers its string locally and only commits (clamped, coerced to a number)
  on blur/Enter, so clearing the field to retype a value doesn't get
  stomped by React re-coercing an empty string to `0` on every keystroke.
- **`"budget"`** (Food, Free) — a monthly cap the user draws down by logging
  purchases through the month. Each item gets `date: dateKey(now)` when
  added; `itemsThisMonth()` filters to the current `monthKey(now)` so past
  months' purchases stay in storage (for a future "view last month" feature,
  not built yet) without counting against the current month's remaining
  amount — nothing deletes old entries, the month just rolls over on its own
  once the calendar turns.
- **Presets** (`category.presets: [{ id, name, amount }]`, `PresetBar` above
  `BudgetView`) are the things bought over and over — a $9.74 Piada lunch.
  Clicking one calls the same `addItem()` as the manual form, so the logged row
  is an ordinary item: editable, deletable, and dated today. Deleting the logged
  row leaves the preset alone and vice versa. Only offered on `"budget"`
  categories — a fixed category's items *are* its budget, so a one-click
  "I bought this again" makes no sense there.
- **Free's `budget` is never read from storage** — `defaultBudget()` sets it
  to `null` as a placeholder. `budgetMath` always computes it live as
  `monthlyIncome + this month's income - (sum of fixed sections) - (every other
  cap)`, so editing any section immediately changes what Free shows, the same
  render it's edited in.
- Ring/color logic: `var(--pine)` (or the category's own color) under 75%
  spent, `var(--amber)` from 75% up to the cap, `var(--tomato)` once
  `remaining` goes negative (shown as "over by $X" instead of "$X left").
  This is plain color logic, not the due-date urgency system — don't reach
  for `taskUrgency` here.
- **Visuals** (above `BudgetView`): `BudgetDonut` is a ring chart of the
  whole month's split across all six categories, drawn with stroke-dasharray/
  stroke-dashoffset arcs. `SegmentBar` fades the same category color per item
  to show a fixed category's internal composition (e.g. Rent vs. Utilities
  within Housing) without needing a second color per item. `BudgetGauge`
  reuses the same arc for Food/Free's spent/remaining, so "budget" reads as a
  countdown rather than a bolted-on chart style. (These arcs used to mirror
  the Session timer's ring; that ring is gone, so Budget is now the only place
  the technique appears.) There's a 6th palette color, `--teal`, added solely
  so Free (whose color would otherwise collide with Investments' pine) gets
  its own hue in the donut/legend.
- **Seeding**: `defaultBudget()` (Rent $400/Utilities $200, Loans $300,
  Roth/Savings $200 each, Claude $17/Spotify $23.58/Gym $76.86, Food budget
  $400, monthly income $3000) is in `sampleData()` for fresh installs;
  `ensureBudgetSeed(data)` backfills it once for existing users, same
  one-time-flag pattern as `ensureRecurringSeeds` (checks `data.budget`
  itself rather than a separate flag, since this seeds the whole object
  rather than merging into an existing array).

## AI assistant

A collapsible right-hand panel (`AiPanel`, bottom of `research-planner.jsx`)
that chats with Claude *and can edit the planner directly* through tool use.
Opened from the header's "✦ Assistant" button; `aiOpen` is `useState` in
`LordOfMyLife`, not persisted.

**It runs on the Claude Agent SDK in Electron's main process, authenticated
by the user's Claude subscription — there is no API key anywhere in this
app, and adding one would start billing them separately.** That choice is why
the assistant is desktop-only: the SDK is a Node library, so in a plain
browser `window.lolAI` is undefined and the panel says so rather than
half-working. Everything else in the app still runs fine in a browser.

Four pieces, and the split matters:

- [electron/agent.cjs](electron/agent.cjs) — the SDK layer. Owns the zod tool schemas, the
  `query()` options, and the message loop. Knows nothing about Electron:
  tool calls go to an injected `callTool(name, input)`. That injection is
  what makes it testable without launching a window.
- [electron/main.cjs](electron/main.cjs) — windows and IPC only. Its `callTool` forwards each
  call to the renderer and waits (`askRenderer`, 20s timeout, correlation-id
  map). **This process is a relay and never learns what a task is.**
- [electron/preload.cjs](electron/preload.cjs) — the whole Node surface the renderer gets:
  start/cancel a query, receive events, answer tool calls. Nothing else. No
  fs, no shell, no generic `ipcRenderer`. Keep it that narrow.
- [src/ai.js](src/ai.js) — renderer-side seam plus `systemPrompt`. `research-planner.jsx`
  owns `runPlannerTool`, the executor, because that's where
  `uid`/`estFor`/`deriveFromSubtasks` live.

A tool call therefore crosses the process boundary twice: SDK (main) → IPC →
`runPlannerTool` (renderer, live `data`) → IPC → SDK. Adding a tool means
touching three places: a zod schema in `agent.cjs`, a `case` in
`runPlannerTool`, and a label in `TOOL_LABEL`.

- **`runPlannerTool(data, name, input)` is pure**: it returns
  `{ data, result }` and never calls `setData`. Every write goes through the
  same helpers the UI uses, so an AI-created task is indistinguishable from a
  hand-made one.
- **Bad input returns an `error` result, it never throws.** The model reads
  the error and corrects itself on the next turn. Same for partially-invalid
  input: `create_project`/`add_phases` keep the good phases and report the
  rest under `rejected`. Only genuine IPC failures come back as `isError`.
- **The executor reads `data` from `dataRef`, not from props.** Consecutive
  tool calls in one turn must each see the previous one's writes, and a
  closure over `data` would hand the second call a stale snapshot.
  `LordOfMyLife` mirrors `dataRef` to `data` via an effect; the executor
  writes to both. (Known limit: a realtime sync push arriving mid-turn gets
  clobbered — same tradeoff as the last-write-wins sync model.)
- **`tools: ["WebSearch"]` in the query options strips every other built-in**,
  so the assistant physically cannot read files or run shell commands on the
  user's machine. `permissionMode: "bypassPermissions"` is only safe *because*
  of that line — there's no TTY and no permission UI, so a prompt would hang
  forever. Don't widen `tools` without revisiting the permission mode.
- `settingSources: []` keeps it from inheriting `~/.claude` settings or this
  repo's own CLAUDE.md. The planner agent is configured only by `agent.cjs`.
- **The Agent SDK owns the conversation transcript.** The panel keeps only a
  `sessionRef` and passes it as `resume` on the next message; "Clear" nulls it
  so a new thread starts. There's no locally-assembled message history to
  corrupt anymore — an earlier version of this feature had to hand-manage
  `tool_use`/`tool_result` pairing, and that whole class of bug is gone.
- Tool names arrive in two forms: bare (`create_task`) over IPC, fully
  qualified (`mcp__planner__create_task`) in the streamed events. `toolLabel()`
  normalises both and returns `null` for anything unrecognised, so the SDK's
  internal tool-search bookkeeping doesn't leak into the transcript.
- Chat transcript is component state, not `data` — don't move it into `data`
  or every message would sync to Supabase and bloat the row.
- **The panel is resizable by dragging its left edge.** The width lives in
  `LordOfMyLife` and is published as the `--aiw` custom property on the `.fw`
  root, which both the panel's `width` and the root's `padding-right` read —
  that's what keeps the panel and the space cleared for it from ever
  disagreeing. Drag listeners go on `window`, not the grip, so a fast mouse
  outrunning the 7px handle doesn't drop the drag. Clamped to
  `AIW_MIN`/`AIW_MAX` and additionally against the viewport, so the planner
  can't be squeezed to nothing. Persisted to `lordofmylife:aiwidth` — a
  per-device UI preference, not synced data, same as the theme key.
- The panel is called "Assistant" in `dark` and **"Wizard" in `fantasy`**.
  Computed once in `LordOfMyLife` as `assistantLabel` and passed down, the
  same theme-conditional-copy pattern as `sessionEmoji`.

## Cloud sync

Optional cross-device sync via Supabase (Postgres + auth + realtime), free
tier. One of the two deliberate exceptions to "everything lives in
research-planner.jsx" (the other is `ai.js`) — [src/sync.js](src/sync.js) owns the Supabase client, auth calls, and
the `planner_data` row (one JSONB row per user, schema in
[supabase/schema.sql](supabase/schema.sql)). `research-planner.jsx` imports plain functions from it;
no Supabase-specific code/types leak into the UI file beyond the `SyncBar`
component, which owns all sync *state* (session, status, debounced push,
realtime subscription).

- Config comes from `VITE_SUPABASE_URL` / `VITE_SUPABASE_ANON_KEY` in
  `.env.local` (gitignored; see `.env.example`). If unset, `supabase` in
  `sync.js` is `null` and `SyncBar` renders nothing — the app is fully
  functional localStorage-only with no signed-in state.
- **Nothing overwrites local data unless the cloud is known to be strictly
  ahead.** `syncPlan({ row, base, dirty })` is the whole decision, extracted as a
  pure function because it is the piece that destroys people's work when it is
  wrong:
  - no row, or the row still reads `base` → **push**. The second is the offline
    case: only this device moved, so its edits are simply the newer ones.
  - not `dirty` → **pull**. We hold nothing unsynced, so the cloud wins.
  - `dirty` and the row has moved → **ask**. `ConflictDialog` lists what exists
    on each side and nothing is written until the user picks.
- **`base`/`dirty` live in `localStorage` under `lordofmylife:sync`**, per-device.
  `base` is the `updated_at` this device last agreed with; `dirty` means edits the
  server hasn't acknowledged, and is written *before* the 600ms debounce so
  quitting while offline still records that work is outstanding.
  **No timestamps are compared between machines** — a device with a slow clock
  would otherwise lose every edit it made.
- **This replaced an unconditional pull, which deleted a day of offline work.**
  Edits made with no connection sat in localStorage; the next launch fetched the
  untouched cloud row straight over them, and the push that followed wrote the
  loss up permanently. If you are tempted to simplify the reconnect path back to
  "fetch, then setData", that is the bug.
- **An edit marks the device `dirty` whether or not there is a live session.** It
  used to happen only once signed in, so tasks added while signed out left no
  record that the device held anything, and the next sign-in pulled the account
  over them. The push effect compares against the last `data` it saw
  (`seenData`), because it also runs on mount and when a conflict closes and
  neither is an edit. **Signing out clears `base`, never `dirty`**, for the same
  reason.
- **`base === null` means this device has never agreed with this account** (first
  sign-in, or signing back in). `syncPlan` then asks if the device holds anything
  the account lacks (`localOnly`) and pulls only if it doesn't. `ConflictDialog`
  takes a `reason`: `"signin"` offers "Keep them" / "Discard them, use my account"
  — replacing an account with one device's copy is never what signing in means —
  and `"diverged"` offers keep the cloud's / keep this device's / **keep both**.
- **Keep both is `mergeData`**: every list a union by id, this device's version
  where both have an item, anything else the cloud has added after. Settings
  come from the cloud; the budget merges item by item; `pomoLog` takes the larger
  count per day. Never deleting has one cost — something deleted on one side
  comes back — and that is the safe direction.
- **Not everything on a device is its user's work.** `sampleData()` flags its
  tasks and project `sample: true`, and the seeded habits carry `seedKey`;
  neither counts as "only on this device" nor is carried by a merge. Without that
  a fresh install's demo tasks joined the account on first sign-in, and a habit
  the user had deleted from their account came back.
- **Signed in is not the same as having a session** — see `account` vs `session`
  in `SyncBar`. An access token lasts an hour, so the first launch of every day
  has to refresh it, and with no connection auth-js's `getSession()` returns
  `null` even though the refresh token is untouched in storage. Keying the
  sign-in form off `session` showed it every morning at work. `savedAccount()`
  in `sync.js` reads the stored login directly; while there's an account but no
  session the chip reads "Offline", edits stay on the device, and it retries on
  `online`, focus and a 60-second interval. auth-js caches a failed refresh for
  60 seconds (`REFRESH_FAILURE_COOLDOWN_MS`), so an `online` event inside that
  window does nothing and reconnecting can take up to about a minute — its own
  30-second ticker and the interval both pick it up. Don't try to beat the
  cooldown; it exists to stop refresh storms.
- **A blocked network must not delete the login** — `guardedFetch` in `sync.js`.
  Office and campus networks answer a blocked host with their own page, and
  auth-js treats any error that isn't a thrown fetch or a 5xx as Supabase
  rejecting the refresh token, and removes the saved session. Measured against
  the real library: an HTML 403 deleted the login; with the guard it's kept. Every
  genuine Supabase response is JSON (or an empty write) from its own origin, so
  HTML, a cross-origin redirect, or a non-JSON error is rethrown as a network
  failure, which auth-js retries. A real rejection is JSON and still signs out.
- **Sign-out is `scope: "local"`.** The default revokes the refresh token on every
  device, so signing out at home signed the work computer out too.
- A failed push leaves edits stranded, so `reconcile()` also runs on the
  `online` event and on window focus whenever `dirty`.
- The realtime subscription **does not apply a remote row while `dirty`** — our
  push is moments away and is the later write.
- Beyond that the model is still last-write-wins per field: two devices editing
  the same task concurrently is resolved by whoever writes second, not merged.
- `skipNextPush` in `SyncBar` exists to stop a remote-applied update from
  immediately bouncing back to the server as if it were a local edit. Keep
  that guard if you touch the push/pull effects.
- **A device ignores its own writes coming back down the realtime channel.**
  Postgres changes are broadcast to every subscriber including the author, so
  `pushCloudData` stamps `_client` (a per-tab id) inside the JSONB blob and
  `subscribeToCloudData` drops any payload carrying it. Without that, your own
  push lands back on you ~600ms later and overwrites anything edited in the
  meantime — which looks exactly like a task un-completing itself just after you
  tick it. `_client` is transport bookkeeping and is stripped on the way in, so
  it never reaches `data` or localStorage. Note this only suppresses *self*
  echo; genuine concurrent editing on two devices is still last-write-wins.

## Theming

Two themes: `dark` (default — modern, Inter/Bricolage Grotesque/IBM Plex
Mono, neutral graphite greys with pine-and-tomato accents — deliberately untinted, so the greens are only ever the accent) and `fantasy` (a leather-and-candlelight
"grimoire" look — Cinzel/EB Garamond/Space Mono, deep brown with gold/
burgundy/moss accents). The active theme is `useState` in `LordOfMyLife`,
persisted to `localStorage` under `lordofmylife:theme` (a separate key from
planner `data` — it's a UI preference, not synced data, and doesn't touch
Supabase). **Toggled by clicking the "Lord of my Life" brand** in the header —
there's no separate theme button; `.brand` is a `<button>` styled to look like
text, and `THEMES` maps the current theme to the one you'd get.

- Applied as `data-theme={theme}` on the root `.fw` div. `:root` in `CSS`
  defines the `dark` palette as the default custom-property values;
  `.fw[data-theme="fantasy"]` overrides them, cascading to everything
  underneath since all rules consume colors/fonts via `var(...)`.
- **Fantasy runs at larger type than `dark`.** EB Garamond has a much smaller
  x-height than Inter, so the same px reads noticeably smaller. The fix is a
  block of per-element overrides right after the palette override — raising the
  root `font-size` alone does almost nothing, because nearly every rule sets px
  directly. If you add a new text style, add it to that list too, and make sure
  the value actually differs from the `dark` base or the override is a no-op.
- **There are two scales, split by font, not by size.** Space Mono has a far
  larger apparent size than EB Garamond, so prose uses `--fsz-body`/`--fsz-meta`
  while *every* mono run (`.tagdue`, `.taskmin`, `.pcount`, `.catcount`,
  `.projmeta`, `.legendamt`, `.gwk`, …) uses `--fsz-mono`. Mixing them is what
  made a subtask's "due Aug 13" shout over the subtask title it annotates.
  Pick the scale by which font the element uses.
- `.tagdue`, `.taskmin` and `.pcount` annotate the same row and are deliberately
  the same size in both themes — they looked untidy when they drifted apart.
- **Fantasy ambience** (`FantasyScene`, above `SyncBar`) is a forest silhouette
  along the bottom plus a handful of drifting golden motes, rendered only when
  `theme === "fantasy"`. All of it is inline SVG and CSS — no image assets, so
  nothing extra to package. Rules to keep if you touch it:
  - `.fscene` is `position:fixed; z-index:0; pointer-events:none`, and `.wrap`
    carries `position:relative; z-index:1` to sit above it. Without that pairing
    the treeline paints over the cards.
  - The forest is masked with a `linear-gradient` to top so the treetops fade
    out; unmasked, a hard silhouette cuts across whatever content is at that
    height.
  - Tree positions are **deterministic**, derived from the index — no
    `Math.random()`. A forest that reshuffled on every render would be exactly
    the distracting movement this is supposed to avoid.
  - Motes take ~45–90s to cross the screen (~20px/s). Faster reads as rising
    rather than drifting and pulls the eye.
- **Completing a task burns it; reopening heals it** — fantasy only.
  - The charred look lives on `.taskrow.done`/`.qrow.done`, *not* in the
    animation, so a finished task stays burnt until it's reopened.
  - The burn is a **wipe, not a fade**: `::before` is a sheet painted in the
    row's normal colour, removed left to right by `charwipe` (a `clip-path`
    inset) to uncover the charred row beneath, while `::after` carries the
    flame along the wipe edge. The heal is the same wipe with a charred sheet
    and a gold-green wisp, uncovering the restored row.
  - **Stacking is load-bearing**: cover at `z-index:0`, the row's children
    lifted to `2`, flame at `3`. Without that the cover paints over the text
    (pseudo-elements outrank in-flow content) and the title appears to be drawn
    in as the flame passes.
  - `flicker` animates opacity/blur only. A second `transform` animation would
    override `flamesweep`'s rather than compose with it.
  - Both are pure CSS on a class the row wears for `BURST_MS`, so the dark theme
    — where none of these selectors match — just flips state as before. The
    particle burst is dark's celebration and is hidden in fantasy.
- **The completed checkbox is an ember seal in fantasy, not a green tick.** The
  ✓ text node is collapsed with `font-size:0` and the glyph comes from
  `.check.on::before`, which avoids threading a per-theme glyph through
  `TaskRow`/`SubtaskRow`/the session rows.
- **`burst` is `{ id, kind }`, not a bare task id.** Fantasy animates *both*
  directions, so `toggleTask`/`updateSubtasks` fire `fireBurst(setBurst, id,
  "done" | "undone")`; dark ignores `"undone"` because nothing matches it.
  `burstClass()` turns that into the row's class and returns `""` when the burst
  belongs to another row. Unchecking a subtask that reopens its parent heals the
  parent, same as unchecking it directly.
- **No backticks anywhere in the `CSS` string** — the whole thing is a JS
  template literal, so a backtick in even a CSS *comment* ends the string and
  the file fails to parse.
- Fantasy-only decoration (ember-glow brand text, button shimmer sweep,
  the Gantt today-line's `wardpulse`, the Focus ring's `runeglow` when
  running) lives in `.fw[data-theme="fantasy"] ...` rules near the top of
  `CSS`, right after the palette override. Keep new decorative animations
  scoped there rather than global — the `dark` theme should stay plain.
  All animations already respect `prefers-reduced-motion` via the existing
  global media query; don't bypass it.
- The Session timer card gets a `running` class purely so the fantasy theme can
  glow (`runeglow`) while a session is active.
- `sessionEmoji` (🍅 in `dark`, 🕯️ in `fantasy`) and `assistantLabel`
  ("Assistant" vs "Wizard") are computed once in `LordOfMyLife` from `theme`
  and passed down to `SessionView`/`AiPanel`. They're the only theme-conditional
  *content* rather than styling — everything else is CSS. If you add more
  theme-flavored copy, follow this pattern rather than duplicating whole
  components per theme.

## Desktop app (Electron)

The app ships as a real Windows desktop app, not just a browser tab.
[electron/main.cjs](electron/main.cjs) creates one `BrowserWindow` that loads `http://localhost:5173`
in dev or `dist/index.html` in production, and owns the assistant's IPC.
`contextIsolation: true` / `nodeIntegration: false` stay on; the only Node
surface the renderer gets is [electron/preload.cjs](electron/preload.cjs) (see "AI assistant").

- `npm run electron:dev` — runs the Vite dev server and Electron together
  (`concurrently` + `wait-on` so Electron waits for port 5173 before launching).
  **The assistant only works under this, not plain `npm run dev`.**
- `npm run electron:build` — `vite build` then `electron-builder`, producing
  a Windows installer under `release/`.
- `npm run app:install` — the same build with `--dir` (no NSIS step, so it's
  fast), then `scripts/make-shortcut.mjs` writes Desktop and Start Menu `.lnk`s
  pointing at `release/win-unpacked/Lord of My Life.exe`. This is how the app
  gets used day to day without a dev server. It deliberately skips the
  installer: a locally built binary has no mark-of-the-web, so Smart App
  Control leaves it alone, while the same app downloaded from Releases is
  blocked outright.
- `vite.config.js` sets `base: "./"` — required so the built `dist/index.html`
  resolves its asset paths under Electron's `file://` protocol; don't remove it.
- **The installer is much bigger now — 162MB.** `@anthropic-ai/claude-agent-sdk`
  pulls in a platform package (`…-win32-x64`) holding a 293MB `claude.exe`,
  which is the agent runtime (NSIS compresses it down). Both are listed in
  `asarUnpack` in `package.json`. To trade self-containment for size, point
  `nativeBinaryPath()` in `agent.cjs` at the user's own Claude Code install.
- **`asarUnpack` alone is not enough, and the failure only appears in a
  packaged build.** The SDK *spawns* that binary, and left to resolve it
  itself it returns the path inside `app.asar` — which `fs.existsSync` happily
  confirms (Electron fakes reads into the archive) but the OS cannot execute.
  The symptom is a misleading SDK error blaming a libc mismatch:
  `"binary at …\app.asar\…\claude.exe exists but failed to launch"`.
  `nativeBinaryPath()` in `agent.cjs` rewrites `app.asar` → `app.asar.unpacked`
  and passes the result as `pathToClaudeCodeExecutable`; in dev the path holds
  no `app.asar` so the rewrite is a no-op. Keep both halves — the unpack rule
  *and* the explicit path — or the assistant breaks in the installed app while
  still working perfectly under `npm run electron:dev`.
- **Releases are built by CI, not by hand.** Pushing a `v*` tag runs
  `.github/workflows/release.yml`, which sets the version from the tag,
  reconstructs `.env.local` from the `VITE_SUPABASE_URL` /
  `VITE_SUPABASE_ANON_KEY` repo secrets, and has electron-builder publish the
  installer to GitHub Releases. Don't bump `version` in `package.json` by
  hand — the tag is the source of truth. The repo is public so that
  `/releases/latest` is shareable; the secrets are what keep the Supabase
  values out of the source.
- **Publishing is done by `gh release create`, not electron-builder's own
  publisher.** That one creates the release as a *draft* by default and raced
  with itself across artifacts, leaving two release objects for one tag — the
  visible one holding nothing but a `.blockmap`. The explicit step attaches only
  the `.exe`; `latest.yml`/`.blockmap` exist for auto-update, which this app
  doesn't do.
- **Code signing is optional and off by default.** `azureSignOptions` is *not*
  in `package.json` — electron-builder switches to the Azure signing manager the
  moment that key exists, so a half-filled config would break every unsigned
  build. Instead the workflow passes `-c.win.azureSignOptions.*` overrides only
  when the `AZURE_SIGN_*` secrets are set, and picks the release notes to match.
  Unsigned matters: SmartScreen has a "Run anyway" bypass, **Smart App Control
  does not** — it blocks unsigned installers outright, so a signature is the
  only thing that makes the download work for those users.
- **Known gotcha**: if the Vite dev server (or anything else watching the
  project directory) is running while you `electron-builder` package the app,
  the file watcher can hold a handle inside `release/win-unpacked.tmp` and
  the final rename fails with `EPERM`. Stop the dev server before packaging.
- **There is a Mac build too, Apple Silicon only.** The `mac` job in
  `release.yml` builds it on a `macos-latest` runner, since the Agent SDK's
  runtime is installed per platform *and* per chip and can't be cross-built from
  Windows. Intel would be a second runner (`macos-13`, `--x64`). A separate
  `publish` job creates the one release and attaches both platforms' files —
  each build creating it would race, the same bug the Windows publisher had. A
  manual run with the version left empty builds both and publishes nothing; the
  files are the run's artifacts. A manual run **with** a version publishes that
  release and creates its tag through the API (`gh release create --target`),
  so a release never depends on being able to push a tag — cloud sessions
  can't. Run against an existing version, it replaces that release's files.
  - **Artifacts keep their upload paths**, so the installers arrive in the
    publish job under `release/`, not beside the notes. `v0.6.0` shipped with
    notes and no files because the publish step looked in the wrong folder and
    treated finding nothing as success; it now fails instead.
  - **It is ad-hoc signed** (`mac.identity: "-"`), not Developer ID signed. Apple
    Silicon won't run unsigned code, and a download whose signature is broken is
    reported as "damaged" with no way past it; an ad-hoc one gets "Open Anyway"
    in Privacy & Security. `hardenedRuntime` is off because with it on, library
    validation rejects Electron's framework under an ad-hoc signature. Signing
    for real needs the $99/yr Apple Developer Program, a Developer ID
    certificate, notarization, and hardened runtime back on.
  - **Mac can't install its own updates** while it's ad-hoc signed — macOS
    refuses an update it can't match to a signature. The feed
    (`latest-mac.yml`, pointing at the `.zip`) is still published, so
    `update:check` knows a version exists; it returns `manual: true` on macOS
    and the pill's button opens the release page instead of restarting. Drop
    `MANUAL_UPDATE` in `main.cjs` once the build is properly signed.
  - The git-checkout update path is Windows-only (it is a PowerShell script), so
    `update:check` skips it on other platforms, as does `npm run app:install`.
  - The workflow's Verify step runs `codesign --verify` and executes the bundled
    `claude` binary from where the packaged app spawns it. CI has no screen, so
    that is the only launch test a build gets before
    someone downloads it.

## In-app update

A pill in the header when the checkout the app runs from is behind its upstream;
opening it offers "Update & restart", which quits the app, rebuilds it, and
reopens it. [electron/updater.cjs](electron/updater.cjs) does the git work, [scripts/update.ps1](scripts/update.ps1) does
the rebuild, [src/update.js](src/update.js) is the renderer seam, `UpdatePill` is the UI.

- **There are two mechanisms and each can only serve one kind of install.**
  `update:check` in `main.cjs` runs the git check first; if it reports a checkout
  it wins, otherwise the installed path is used, and the reply carries
  `kind: "git" | "app"` so `UpdatePill` knows which words and which action apply.
  - **`kind: "git"`** — a copy running from a checkout, which is what
    `npm run app:install` produces. It pulls and rebuilds. `electron-updater`
    cannot do this: it only knows how to run the NSIS installer, which lands in
    `AppData\Local\Programs` — a different directory from
    `release/win-unpacked` — so it would leave two copies and keep launching the
    stale one.
  - **`kind: "app"`** — everyone who installed the `.exe`. `electron-updater`
    reads `latest.yml` from the GitHub release. `autoDownload` is **off**: the
    installer is 160MB and that is someone's bandwidth, so the pill asks, reports
    progress over `update:progress`, and only then restarts into it.
  - electron-updater is `require`d lazily, because it throws when unpackaged.
- **The release must carry `latest.yml` and the `.blockmap`, not just the `.exe`.**
  `latest.yml` is the feed; without it an installed copy can never discover a new
  version. The `.blockmap` lets it fetch only the changed parts. `package.json`'s
  `publish` block is what makes electron-builder generate them *and* what bakes
  `app-update.yml` into the build telling it which repo to read.
- **Unsigned builds pass `-c.win.verifyUpdateCodeSignature=false`.** With no
  publisher to check the downloaded installer against, electron-updater refuses
  the update rather than skipping the check. Signed builds keep the verification,
  so the workflow only passes the flag on the unsigned branch. Note the `-c.x.y`
  form works under `bash` but is mangled by PowerShell, which reads it as a
  config *path* — the workflow uses `shell: bash` throughout for this reason.
- **The helper is launched with `cmd /c start`, and both halves of that matter.**
  Node's `detached: true` sets `DETACHED_PROCESS` on Windows, which gives the
  child no console — and `powershell.exe` needs one, so it exits before running a
  single line, silently, because stdio is ignored. A child spawned *without*
  `detached` runs but is killed when the app quits, which is the one thing it
  exists to outlive. `start` gives it a fresh console (which doubles as the
  progress window) and leaves it independent. cmd re-parses the command line and
  the exe path contains spaces, so that round trip is covered by a test.
  **Testing the script by running it directly proves nothing about this** — that
  is exactly how the bug shipped.
- The script writes a transcript to `release/update.log`, because a console that
  closes with the window leaves nothing to diagnose a failed update with.
- **Build after committing, never before.** `__BUILD_COMMIT__` is `git rev-parse
  HEAD` at build time while the build's *content* comes from the working tree, so
  building first and committing second stamps the parent commit and the pill
  lights up claiming a change the build already contains. The update script gets
  this right for free (it pulls, then builds); only hand-runs of
  `npm run app:install` can get it wrong.
- **The rebuild cannot happen in-process.** The running exe is inside the
  directory electron-builder replaces, and Windows won't overwrite it while it's
  open — the `EPERM` in "Known gotcha" above, from the other direction. So
  `run()` spawns a detached PowerShell script with this process's pid, and main
  quits ~500ms later; the script waits for that pid, then pulls, installs,
  builds, rewrites the shortcuts and relaunches. Its console window is the
  progress UI, since by then there's no window left.
- **Two things count as out of date, and the second is the common one.** The
  remote can be ahead of the checkout, *or* the checkout can be ahead of this
  build. Commits usually land locally and get pushed in the same breath, so HEAD
  matches `origin/main` while `release/win-unpacked` is older than both —
  comparing against the remote alone would sit there silently forever.
  `vite.config.js` stamps the build's commit in as `__BUILD_COMMIT__` (empty
  outside a checkout, which just disables that half), and `check()` returns
  `head` for it to be compared against.
- **A dirty tree only blocks the first case.** A plain rebuild over local edits
  is exactly what `npm run app:install` already does, so blocking it would be
  wrong; a pull genuinely can't fast-forward, so that one is disabled.
- `repoRoot()` **walks up** looking for `.git` + `package.json` rather than
  counting `..`: in dev the app path is the repo, in an unpacked build it's four
  levels below it, and walking handles both without branching.
- **A dirty tree is detected during the check**, not discovered halfway through
  a failed pull — it disables the button and says why. The pull is `--ff-only`
  for the same reason.
- The check is a `git fetch`, polled on a 30-minute interval and on refocus.
  **A failed check renders nothing**: if git is missing, or the app isn't in a
  checkout, or the network is down, the pill just doesn't appear. A planner
  shouldn't nag about git.
- `npm install`, not `npm ci`, in the script — `ci` wipes `node_modules` and
  would redownload the Agent SDK's ~300MB runtime on every single update.
- If any step fails the script says so, notes that nothing was replaced, and
  reopens the version you had. `--dir` builds to a temp directory and renames,
  so a failed build leaves the previous one intact.

## Web app

The same source is also served from GitHub Pages at `https://lordofmylife.net`.
It is **not a port** — it is a
second Vite mode over the same file, because the app was always browser code
(`npm run dev` has run it in a tab from the start) and each Electron-bound piece
already sat behind a seam that feature-detects its bridge.

- **`vite build --mode web` is the whole switch** (`npm run build:web`), and
  `vite.config.js` branches on it twice: `base` becomes `/` rather than `"./"`,
  and `vite-plugin-pwa` is added. **The Electron path must keep the relative
  base** — it loads `dist/index.html` over `file://`. The absolute base isn't
  cosmetic either: a service worker's scope and the manifest's `start_url` are
  resolved as real paths.
- **`base` and `public/CNAME` have to change together.** The base is the site
  root because the custom domain serves it there; it was `/lord-of-my-life/` while
  the site lived on a repo subpath. Publish one without the other and every asset
  404s. Sequencing matters too: the DNS records have to resolve *before* the CNAME
  is published, or GitHub starts redirecting the old URL to a domain that answers
  nothing.
- **The Cloudflare records must be DNS-only, not proxied.** GitHub issues the
  certificate through an HTTP challenge on the domain, and Cloudflare's proxy
  answers that itself, so "Enforce HTTPS" never becomes available behind an
  orange cloud.
- **Changing the origin stranded any signed-out browser data.** `localStorage` is
  per-origin, so work someone did on the old `github.io` URL without an account
  did not follow them to the new domain. Signed-in data was safe — it was in
  Supabase. Worth remembering before ever moving the origin again.
- **Everything else feature-detects rather than reading the mode.** The one
  exception is `WEB_BUILD` in `research-planner.jsx`, which hides the assistant:
  a missing bridge is something to explain in dev, but on the web the assistant
  is a feature that doesn't apply and shouldn't be offered at all. Don't reach
  for `WEB_BUILD` where "is there a bridge" already answers the question.
- **The service worker is what makes it the same app rather than a website.** A
  tab with no service worker simply fails to load with the network down, which
  would throw away the offline behaviour "Cloud sync" describes at length — and
  the person that behaviour was built for opens this on a network that blocks
  Supabase every morning.
- **There is no update pill on the web, and there must not be one.** A website
  should simply be current; a version number to accept is desktop furniture,
  needed there only because updating means quitting and reinstalling. So the
  worker is `registerType: "autoUpdate"` (skip waiting, claim the page) and
  `updaterAvailable()` is false without the Electron bridge, which is what keeps
  `UpdatePill` from rendering at all. `src/update.js` still owns `kind: "git"`
  and `kind: "app"`; the web has no `kind`.
- **The reload that takes a new build happens during startup only**
  (`initWebApp`, `STARTUP_MS`). Installing one means downloading the whole
  precache, so it cannot be instant — but a page that reloads while someone is
  typing takes the sentence with it, so it is skipped once they have touched the
  page or the window has passed. They get it the next time they open the app,
  which is what "always launches the latest" actually means. Two guards, both
  load-bearing: **a page with no controller is a first visit**, and the worker
  claiming it is not an update — reloading there restarts the app for no reason
  (this is exactly the bug that showed a first-time visitor an update); and
  nothing polls for updates, so a long-open tab is never interrupted.
- **Google Calendar signs in differently and it is visible to the user.** A tab
  has no loopback listener, so `gcal.js` uses Google Identity Services' token
  client, which returns an access token and **no refresh token**. So a browser
  connection is an hour long, renewed silently on the existing 5-minute poll,
  against the desktop's days. It needs a *separate* OAuth client of type "Web
  application" (`VITE_GOOGLE_WEB_CLIENT_ID`) — a desktop client id is rejected
  outright. After one silent renewal fails, `needsClick` stops it retrying:
  renewal opens a popup, and a popup outside a click is blocked, so without the
  flag it would throw a blocked window at the user every five minutes all day.
  The fetch deliberately mirrors `electron/gcal.cjs`'s `listEvents` shape so
  `toPlannerEvent` stays the only RFC3339 → wall-clock conversion.
- **Two tabs are a case the desktop never has.** Both hold their own `data` and
  write the same localStorage key, so the second one's debounced save would land
  on top of the first's work. A `storage` event never fires in the tab that
  caused it, so anything arriving is another tab's: adopt it outright, or
  `mergeData` it when this tab has a save still pending. `saveData` returns what
  it wrote so a tab can recognise its own value echoing back and stop the two of
  them writing at each other forever. Adopting marks the device dirty and pushes
  once, which is correct — it really does now hold work the cloud may not.
- The anon key ships in the bundle exactly as it already does inside the
  installer; `supabase/schema.sql` restricts every row to its own user. What
  *does* need doing by hand is adding the Pages URL to Supabase's Site URL and
  Redirect URLs, or confirmation emails point at localhost.
- `.github/workflows/pages.yml` deploys on every push to `main` — no tag, unlike
  releases. Plain `npm ci` there: skipping install scripts to avoid the Agent
  SDK's platform binary also skips esbuild's, and Vite then won't build.
- The icons and the share card are committed PNGs rendered by
  `scripts/make-icons.cjs` (run by hand under Electron), so neither CI nor a
  contributor needs an image toolchain. **The artwork lives in `design/`, not
  `public/`** — sources shouldn't be published beside the thing built from them;
  the one exception is `icon.svg`, which is copied across because it is served
  as the favicon itself.
- **`og.png` is excluded from the precache** (`globIgnores`). Only link scrapers
  ever fetch it, so precaching it made every visitor download 40KB they would
  never see. Open Graph URLs must be **absolute** — a relative one is resolved
  against the scraper rather than the page and silently unfurls nothing.
- **`index.html` parks a plain description of the app inside `#root`**, which
  `main.jsx` clears before mounting. It is a real loading state, not hidden text
  for crawlers: it says what the page is while the bundle arrives, and a crawler
  running no JavaScript finds something other than an empty div. What Google
  actually indexes after rendering is the app, which is someone's task list —
  so the title, the description and this block are the only real content the
  site has, and there isn't much more to give it.
- **The `<title>` is written for a search result, so the Electron window can't
  use it** — `main.cjs` pins its own title and preventDefaults
  `page-title-updated`, or the desktop app's title bar reads like a listing.
- **It is used on iPads, so touch is not hypothetical.** Dragging is pointer
  events (see "Categories"), and two CSS rules matter as much as the JavaScript:
  a long press is how a drag is asked for, and iOS answers one by selecting the
  text under it and raising the magnifier unless `-webkit-touch-callout` and
  `user-select` are off — which is exactly what a dragged task looked like on an
  iPad. Inputs opt back in, or you cannot put the caret in the middle of what you
  typed.
- **`@media (hover: none)` is the last block in `CSS`, deliberately.** There is
  no hover on a touch screen, so every control that only appears on one — the
  delete and edit buttons, the section grip, the calendar's resize strips — is
  simply not there. It sits last because the base rule hiding `.xbtn` is declared
  much further up, and in one flat sheet a matching rule declared later wins: put
  this block anywhere earlier and it quietly does nothing.
- **Phone widths are still not designed for.** The layout holds down to about
  820px (an iPad in portrait) with no horizontal scroll, but the side panels
  assume a wide window; a phone pass is a separate change.

## Settings

The gear in the header, `SettingsPanel`. **Deliberately not a tab**, since which
tabs exist is one of the things it controls — hiding the way back in would be a
trap.

- Everything lives in `data.settings` and is **read through a helper with a
  default** (`visibleViews`, `textScale`, `fantasyFont`, and the `!== false`
  reads for `breaks`/`sounds`), so data saved before a setting existed needs no
  migration. They sync, unlike `theme`, which stays per-device: these describe
  the planner, not the machine.
- **`tabs`** is the visible view keys. Two guards, both load-bearing: the last
  one can't be removed, and an effect moves `view` to the first visible tab if
  you hide the one you're standing on — otherwise the app renders a blank page
  with no way back.
- **`textSize`** applies `zoom` on the `.fw` root (0.9 / 1 / 1.14). `zoom` scales
  layout as well as type, which is what makes it a one-line change against an app
  whose sizes are all hardcoded px. It doesn't disturb the fixed-position
  `.fscene` or the side panels.
- **`fantasyFont`** picks from `FANTASY_FONTS` and is applied by writing
  `--font-display`/`--font-body`/`--font-mono` inline on the root, so it overrides
  the theme's own tokens without a second `[data-theme]` block. Every family is in
  the one Google Fonts `@import`; the browser only downloads faces that actually
  render, so listing them all costs one stylesheet request, not fifteen fonts.
- **`picker`** chooses between the list and grid section pickers in Session (see
  "Session queue"); anything but `"grid"` is the list, so no migration.
- **`clock24` and `sounds` are read from module-level mirrors** (`CLOCK_24`,
  `SOUND_ON`) rather than passed down, because `fmtClock`/`fmtHM` are wanted at
  every depth and `tone()` isn't a component at all. An effect keeps them in step.
  Safe *only* because neither can change without `data` changing too, so the
  render that follows already sees the new value — they are display-only, and
  nothing may branch on them for state.
- Times are formatted by `fmtClock` (a Date), `fmtHM` (a stored "HH:MM"), and
  `fmtMin` (minutes past midnight). Use one of those rather than
  `toLocaleTimeString` inline, or that spot won't follow the 12/24 setting.

## Performance

The app is meant to be idle-cheap. A user reported it holding ~20% GPU; the cause
was continuous compositing, and the rules below are what keep it down.

- **Never animate `box-shadow`, `text-shadow`, or `filter` in a looping
  animation.** None of them can be composited, so every frame repaints the
  element on the CPU and re-uploads it to the GPU, 60 times a second, forever.
  Put the glow on a pseudo-element with a *static* shadow and animate `opacity`
  instead — that runs on the compositor and is close to free. `overduepulse` is
  the worked example; it replaced `overdueglow`, which repainted once per overdue
  task per frame and was **not** theme-scoped, so it ran in `dark` too.
  - `.gbar` is `overflow:hidden`, which clips a pseudo-element's outer glow, so
    the overdue Gantt bar keeps a static shadow rather than pulsing.
  - `emberglow`, `wardpulse` and `runeglow` still animate shadows. Each is a
    single fantasy-only element, so they're left alone — but don't add more.
- **`.fw.idle` pauses every animation** (`animation-play-state: paused`) whenever
  the window is hidden **or** unfocused. Chromium throttles background *tabs*,
  but a desktop window that is merely unfocused keeps compositing every frame, so
  ambience nobody is looking at costs GPU indefinitely. Measured: fantasy with
  eight overdue tasks runs 39 continuous animations, all of which stop. Safe
  because everything animated here is decorative or transient, and the timer is
  driven by an absolute end time rather than by frames.
- **The pomodoro polls at 250ms but only calls `setLeft` when the displayed
  second changes.** The digits are mm:ss, so three of every four polls were
  re-rendering the whole app to produce identical output.
- `prefers-reduced-motion` already disables every animation outright; don't
  bypass it.
- **GPU preference is left to Chromium.** `electron/main.cjs` reads `LOML_GPU`
  (`high` forces the discrete card, `low` pins the integrated one) but sets
  nothing by default. Forcing the discrete GPU lowers the percentage a task
  manager reports while raising the watts behind it, because the work moves to a
  larger chip that would otherwise stay asleep. For a planner the integrated GPU
  is the right one; the fix for high usage is to do less work.

## Conventions

- No comments explaining *what* code does — the file already favors compact,
  readable helpers. Only comment non-obvious *why* (there are a couple near
  the storage/audio helpers).
- Keep everything working with plain `useState`/`useEffect` — no external
  state or data-fetching libraries needed for a local-only planner.
- When adding UI, match the existing visual language: pill buttons, the
  `--pine`/`--tomato` accent pair, `var(--font-mono)` for numeric/meta text,
  `var(--font-display)` for headings — never a literal font name, so it
  works in both themes.
- **Check a new class name against the rest of `CSS` before using it.** It is one
  flat stylesheet with no nesting or modules, so a repeat quietly takes whichever
  rule comes last — `.calgrip` for the calendar's resize strips silently
  inherited the calendar panel's width handle, and the strips came out full
  height and pinned to the right rather than at the two edges.
- **Specificity, too**: `.fw input` sets `font-family:inherit`, so a bare class
  on an `<input>` cannot change its font. `.roomjoin` asked for the mono face for
  a long time without ever getting it. Scope such a rule to `.fw`.
- **The z-index order is**: `.fscene` 0, page content 1, the side panels 40 (their
  drag handles 41, the task timer 40), the header **50**, modals and the sync
  conflict dialog 60 (`.setwrap`). The header is above the panels because it is a
  stacking context — sticky with a z-index — so anything that drops out of it,
  like `.updpanel`, is capped at whatever the header itself is and can't be
  lifted clear with a z-index of its own. The panels don't overlap the header
  horizontally, since `.fw.calopen`/`.fw.aiopen` inset the whole page by their
  width; the one exception is the assistant going full width under 900px, which
  is why that media query bumps it to 55.
