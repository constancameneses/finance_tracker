# Work-item — Email expense detection and confirmation

## Purpose

Detect likely expenses in new Gmail messages and minimize incorrect records.

## Acceptance criteria

- The app analyzes only new Gmail messages after connection.
- It does not import historical email.
- A record is created automatically only when merchant/provider, amount, and date are identified confidently.
- Missing or conflicting details create a confirmation task instead of an automatic expense.
- An uncertain record shows the source email-derived details and available editing fields.
- If the funding source is unclear, the record defaults to Salary.
- The user can confirm, edit, or reject the record.
- Confirmed records enter categories and monthly totals.
- The user can edit or remove the source data without changing the Gmail message.

## Missing before implementation

- Confidence rule and threshold.
- Merchant/entity normalization.
- Duplicate-email handling.
- Exact confirmation interaction.
- Test and accessibility targets.
