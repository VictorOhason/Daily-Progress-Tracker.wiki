# Requirements Needed for this project to be as complete as possible.

Habit Tracker — Requirements Specification v1.1

Requirements updatedNo code written

Your decisions are now incorporated into the draft specification. The project remains in Stage 1: Requirements Gathering. The new requirements cover flexible weekly schedules, missed versus not-due states, rest days, offline functionality and email/password authentication.

1. Confirmed project definition

Platform

Responsive web application, accessible across devices.

Primary goals

Consistency, progress tracking, discipline, streaks and statistics.

Data and access

Personal use, email/password sign-in, cross-device synchronisation and offline capability.

Dynamic management

Create and manage habits and categories through the interface without modifying source code.

2. Updated functional requirements

The original requirements remain in place, with the following refinements and additions.

ID	Requirement	Priority
FR01	Create habits with a name and category.	Must
FR02	Edit, archive or delete habits.	Must
FR03	Create, rename and manage custom categories dynamically.	Must
FR04	Record and undo a habit’s completion for a selected date.	Must
FR05	Persist completion records against the correct habit and date.	Must
FR06	Calculate current and longest streaks using the agreed rest-day rules.	Must
FR07	Display weekly and monthly statistics.	Must
FR08	Display historical completion in a calendar.	Must
FR09	Create, view and edit personal reflections.	Should
FR10	Synchronise data across the user’s devices.	Must
FR11	Preserve historical records when a habit is renamed or recategorised.	Must
FR12	Manage habits and categories through an admin-style interface.	Must
FR13	Distinguish completed, missed, incomplete and not-due habits where applicable.	Must
FR14	Require secure authentication for synchronised personal data.	Must
FR15	Allow each habit to be scheduled on selected weekdays.	Must
FR16	Support planned rest days without automatically breaking a streak.	Must
FR17	Allow daily records to be created or updated while offline.	Must
FR18	Synchronise offline changes when connectivity returns.	Must
FR19	Provide email/password account registration, sign-in and password recovery.	Must

Terminology note: “Incomplete” means a scheduled day is still in progress. “Missed” means a scheduled day has ended without completion. “Not due” means the habit was not scheduled for that date. A rest day is an intentional exception to the schedule or streak calculation, not necessarily a missed habit.

3. Updated non-functional requirements

These are proposed measurable targets. They remain subject to validation before becoming final acceptance requirements.

ID	Requirement	Proposed target
NFR01	Performance	95% of dashboard and completion requests finish within 2 seconds under agreed test conditions.
NFR02	Accessibility	Core journeys conform to WCAG 2.2 AA.
NFR03	Responsiveness	Core features work from 320 px viewport width without unnecessary horizontal scrolling.
NFR04	Security	HTTPS for network traffic; authenticated users cannot access other users’ private records.
NFR05	Data integrity	Saved changes survive reloads and subsequent sign-ins.
NFR06	Synchronisation	Online updates appear on other connected devices within 5 seconds under normal network conditions.
NFR07	Reliability	Failed saves and sync operations are clearly reported; unsaved changes are not presented as saved.
NFR08	Compatibility	Core journeys pass on the latest stable Chrome, Firefox, Safari and Edge at release.
NFR09	Maintainability	New habits and categories require no source-code changes or redeployment.
NFR10	Privacy	Habit data is private by default, with documented retention and deletion behaviour.
NFR11	Offline operation	Previously loaded core screens and habit records remain usable offline; local changes are retained until sync succeeds.
NFR12	Authentication	Passwords are stored using a suitable password-hashing mechanism, never as plaintext.
NFR13	Conflict handling	Conflicting offline edits are detected and resolved according to a documented policy without silently losing data.

4. Updated acceptance criteria

These extend the original acceptance criteria and provide specific tests for your new decisions.

Scheduling and rest days

* AC13 — Weekday scheduling: Create a habit scheduled for Monday, Wednesday and Friday. Verify it is due on those days and not due on Tuesday, Thursday, Saturday or Sunday.
* AC14 — Missed status: Leave a scheduled habit incomplete until the configured end of its day. Verify that it becomes missed rather than not due.
* AC15 — Rest days: Configure an eligible rest day and verify it does not break the streak. Confirm that an ordinary missed scheduled day behaves according to the agreed streak rules.
* AC16 — Historical accuracy: Change a habit’s future schedule and verify that previous completion records and historical schedule interpretations remain correct.

Offline operation and synchronisation

* AC17 — Offline completion: Load the tracker, disconnect from the internet, mark a habit complete and verify the change persists after reloading the supported offline application.
* AC18 — Recovery: Reconnect and verify that the offline completion synchronises to the server and another device without creating duplicate records.
* AC19 — Failed sync: Simulate a sync failure. Verify the user can identify unsynchronised changes and that the application retries or provides a recovery action.
* AC20 — Conflicting edits: Modify the same record on two devices while offline. Verify the agreed conflict-resolution policy is followed without silently discarding data.

Authentication

* AC21 — Registration and sign-in: Register with a valid email address and password, then sign in with those credentials.
* AC22 — Invalid credentials: Reject invalid sign-in attempts without revealing sensitive account information.
* AC23 — Password recovery: Complete a secure password-reset flow using a valid recovery mechanism.
* AC24 — Data isolation: Verify that one account cannot access another account’s habits, categories, reflections or completion history.

5. Streak rules — one important decision remains

You selected “allow rest days,” but we still need to define exactly how streaks behave. For example, a habit scheduled on Monday, Wednesday and Friday could have a streak of three consecutive scheduled completions, even though calendar days elapsed between them.

My recommendation is to calculate streaks based on scheduled days, not consecutive calendar days.

Under that approach:

* Completing Monday, Wednesday and Friday counts as three consecutive scheduled completions.
* Tuesday and Thursday do not break the streak when they are not scheduled.
* A deliberately approved rest day does not break the streak.
* Missing a scheduled day after it ends breaks the current streak.
* The longest streak remains recorded even after the current streak breaks.

This is a proposed rule, not yet a confirmed requirement.

6. Confirmed decisions versus remaining assumptions

Confirmed

* Web application with cross-device sync.
* Personal-use tracker.
* Selected-weekday schedules.
* Separate missed and not-due states.
* Rest days should be supported.
* Offline recording and later synchronization.
* Email/password authentication.
* Dynamic habit and category management.
* Daily check-offs, streaks, statistics, calendar and reflections.

Still to decide or validate

* Exact streak and rest-day calculation rules.
* Whether habits can have start dates, end dates or target counts.
* How deletion affects historical records; archiving is the safer default.
* Whether offline changes are stored locally using browser storage and how long they are retained.
* How simultaneous edits from multiple devices are resolved.
* Time-zone behavior and the exact time a scheduled day becomes missed.
* Backup, export and account-deletion requirements.
* Final performance and sync targets, tested under defined conditions.

7. Stage 1 exit criteria

The draft is now much more complete, but I would not yet mark requirements gathering as fully approved. The main outstanding issue is the precise scheduling and streak behavior, followed by the handling of offline conflicts and historical data.

Once those decisions are agreed, the requirements can be baselined. The next stage will be Planning, covering the architecture, data model, technology choices, milestones and MVP implementation order. No code has been written.
