# Work-item — Payment and trial alerts

## Purpose

Notify the user early enough to prepare for due payments and free-trial end dates.

## Acceptance criteria

- Bill/subscription entries generate alerts 3 days before and on the due date.
- Free-trial entries generate alerts 7 days before, 3 days before, and on the end date.
- Alerts are delivered on mobile and in the web browser.
- An alert identifies the entry and relevant date.
- The user can open the associated calendar entry from the alert.
- Cancelled or changed entries do not retain stale alerts.

## Missing before implementation

- Notification permission behavior and browser/background limits.
- Notification provider and scheduling implementation.
- Test, accessibility, performance, and deployment targets.
