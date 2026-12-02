# Work-track — Email, calendar, and renewals

## Outcome

The user receives an organized view of likely purchases and upcoming bills/subscriptions, and has enough notice to act before trials or due dates.

## Scope

- Connect and disconnect Gmail with explicit read-only authorization.
- Detect new email expenses only after connection.
- Ask for confirmation when expense details are uncertain.
- Keep, edit, and delete imported records.
- Show due dates and trial-end dates in an interactive calendar.
- Mark payments pending or paid.
- Send bill and trial alerts on the approved dates.

## Work-items

- [Gmail connection and data controls](../work-items/gmail-connection-and-data-controls.md)
- [Email expense detection and confirmation](../work-items/email-expense-detection-and-confirmation.md)
- [Payment calendar and status](../work-items/payment-calendar-and-status.md)
- [Payment and trial alerts](../work-items/payment-and-trial-alerts.md)

## Blocking decisions

- Gmail provider configuration and backend details.
- Confirmation UX for incomplete or uncertain email detections.
- Security, retention, and exact data-deletion behavior.
- Test strategy, accessibility, performance, and deployment targets.
