## Habit Tracker — Requirements v1.1

Project status: Requirements gathering
Development status: No code written yet

### 1. Project Overview

Build a responsive web application that helps users build habits, track progress, and stay consistent.

The app should support:

Creating and managing habits and categories.
Tracking daily completions.
Monitoring streaks and statistics.
Viewing past progress in a calendar.
Writing personal reflections.
Signing in with an email and password.
Syncing data across devices.
Using the app offline and syncing changes when internet access returns.

### 2. Functional Requirements

Users must be able to:

Create, edit, archive, and delete habits.
Create and manage their own categories.
Schedule habits for specific days of the week.
Mark habits as complete or undo a completion.
View their current and longest streaks.
View weekly and monthly statistics.
View completion history in a calendar.
Create and edit personal reflections.
Access their data across multiple devices.
Use the app offline and sync changes when reconnected.
Register, sign in, and reset their password securely.

Changing a habit's name or category must not affect its history.

### 3. Habit Statuses

Each habit should have a clear status for each date:

Completed: The habit was completed.
Incomplete: The habit is due today but has not been completed yet.
Missed: The scheduled day ended without completion.
Not due: The habit was not scheduled for that day.
Rest day: A planned break that should not automatically break a streak.

### 4. Scheduling and Streaks

Users must be able to choose which days of the week a habit is scheduled for.

For example, a habit could be scheduled for Monday, Wednesday, and Friday only.

Proposed streak rules
Completing three consecutive scheduled days counts as a streak of three, even if other calendar days fall between them.
Unscheduled days do not break a streak.
Approved rest days do not break a streak.
Missing a scheduled day breaks the current streak.
The longest streak is saved even when the current streak ends.

Note: These streak rules still need to be confirmed.

Changing a schedule must not damage historical completion records.

### 5. Offline Support and Sync

The app must:

Allow users to record completions while offline.
Save offline changes locally.
Sync changes when the internet connection returns.
Clearly show when changes have not synced.
Handle sync failures without losing saved changes.
Detect conflicting edits made on different devices.

Previously loaded core screens and habit records should remain usable offline.

### 6. Security and Privacy
Users must sign in to access their personal data across devices.
Users must not be able to access another account's data.
Passwords must never be stored as plain text.
Network traffic must use HTTPS.
Users' habit records and reflections must remain private.
Account deletion and data-retention rules must be defined.

### 7. Performance and Compatibility
The app should:

Work on mobile phones, tablets, and desktop computers.
Support the latest stable versions of Chrome, Firefox, Safari, and Edge.
Be accessible to users with disabilities.
Load key screens and process completion requests within 2 seconds in 95% of tested cases.
Sync online changes to other connected devices within 5 seconds under normal conditions.
Clearly report failed saves and sync operations.

These performance targets still need to be tested and confirmed.

### 8. Acceptance Criteria
The project will meet its core requirements when:

Habits can be created, edited, archived, and deleted.
Custom categories can be managed without changing code.
Habits are only due on their scheduled days.
Completed, incomplete, missed, not-due, and rest-day states work correctly.
Streaks follow the agreed rules.
Historical records remain accurate when schedules change.
Weekly and monthly statistics display correctly.
Offline changes are saved and sync without creating duplicates.
Sync failures and conflicting edits are handled safely.
Registration, sign-in, and password recovery work.
Users cannot access other users' private data.
The app works across supported screen sizes and browsers.

### 9. Decisions Still Needed
Before development begins, decide:

Final streak and rest-day rules.
Whether habits can have start dates, end dates, or target counts.
Whether deleted habits retain their history. Archiving is the recommended default.
How offline data is stored and retained.
How conflicting changes across devices are resolved.
How time zones and the end of a scheduled day are handled.
Whether users can export or back up their data.
What happens to user data when an account is deleted.
Whether the proposed performance targets are achievable.

### 10. Next Step
Finish the remaining decisions, review the requirements, and agree on the final specification.

Once the requirements are clear, move on to system design and implementation planning.

Current stage: Requirements gathering. No code has been written yet.