# Practice case 01: exception inbox

Built from public information about AI invoice automation. No real company data.

## Prompt
An AI agent processes incoming supplier invoices and matches them to purchase orders. Most go through on their own. The ones the agent isn't sure about land with the accounts payable team, who today handle them by email and spreadsheets.

Design and prototype how the AP team reviews and resolves those exceptions.

## How to run it (1 hour, timer on)
1. `frame-problem` with this prompt. Say your answers out loud.
2. `build-prototype` for the first slice.
3. `demo-pitch`, then say it out loud in 90 seconds.

## Fake data ideas
- Exception reasons: amount doesn't match the PO, unknown supplier, missing PO number, possible duplicate, VAT mismatch
- Agent confidence: 0–100%
- Fields: supplier, invoice number, amount, PO, date, due date, reason, confidence, suggested fix

## Questions to expect
- What's your success metric? (e.g. % of invoices processed with no human touch, time to resolve an exception)
- How does the user trust what the agent suggests?
- What did you leave out and why?
- What would you test first with real users?
