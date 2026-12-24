# Functional review

This review combines automated API and backup checks with a walkthrough of the running local app using the seeded student and instructor accounts. The automated API tests use a disposable SQLite database.

## Results

- `python -m unittest discover -s tests -v`: 20 tests passed. Coverage includes login and account privacy, role and ownership checks, courses and enrollment, assignments, announcements and reminders, project files, personal tasks and subtasks, recurrence, submission attempts and downloads, grading, notifications, analytics, CSV export, staff administration, backup and restore, and security headers.
- `python scripts/clean_install_check.py`: passed with schema version 4 and seeded demo data.
- `python -m compileall -q backend tests scripts`: passed.
- Browser walkthrough: student dashboard and task editing, project workspace and linked assignment, instructor assignment board, grading and feedback, analytics, and student notifications all rendered and responded in the local app.

## Changes from the review

- Students can edit an active personal task in place, including its title, due date, priority, recurrence, project, and notes.
- API routes that load the signed-in user now reject a deleted or inactive account with `401 Unauthorized`, including when an old JWT is still present.
- Added API checks for account deletion and stale tokens, project updates and archiving, task deletion, current submission downloads, and cross-user file access.

## Screenshots

The ten PNGs in [`screenshots/`](screenshots/) are captures of the running local UI with demo data. The root README presents all ten student and instructor views in a gallery.

## Environment limits

The local SQLite path and browser flows were checked. Docker Compose with PostgreSQL and ClamAV, SMTP password recovery, and the hosted deployment were not exercised in this review.
