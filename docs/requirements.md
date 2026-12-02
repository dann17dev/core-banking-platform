# Initial requirements

- Use fictional customers and money only.
- Monetary values must be exact; reject unsupported precision and currency mismatches.
- Ledger postings must balance per currency and commit atomically.
- No overdraft in the initial account model.
- Duplicate transfer requests must not create duplicate postings.
- Corrections use compensating entries rather than deleting posted history.
- Enforce authorization before exposing account data.
- Never commit credentials or real customer information.
- Test rollback, concurrency, invalid input and duplicate requests before claiming financial correctness.
