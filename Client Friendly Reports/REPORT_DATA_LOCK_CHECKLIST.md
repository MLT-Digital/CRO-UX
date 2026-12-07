# Report Data Lock Checklist

Use this checklist before finalising any client report.

1. Identify the tracked contact types first
- Calls
- Forms
- Live chat
- WhatsApp
- Callback requests
- Any other enquiry action directly evidenced in the client data

2. Build a coverage map for each source
- Mark each source as `complete`, `partial`, or `proxy only`.
- `complete` means the source safely covers the full report-level enquiry definition for the same period.
- `partial` means it covers only one contact type or one part of the journey.
- `proxy only` means it shows intent, not a confirmed enquiry.

3. Pick the correct headline label
- Use `Enquiries recorded` only when one source or reconciled report safely covers the full enquiry definition for the period.
- Use `Calls recorded` if only calls are safely measurable.
- Use `Forms recorded` if only forms are safely measurable.
- Use `Tracked enquiries (partial coverage)` if multiple sources exist but no safe deduplicated total is evidenced.

4. Lock one headline source
- Use one primary source file for the headline metric.
- Prefer a reconciled reporting total if it clearly states the total and components for the same period.
- If no single source safely covers the full definition, do not force a combined total.

5. Reconcile arithmetic before using totals
- If a report gives total enquiries plus calls and forms for the same period, total enquiries must equal calls + forms.
- If the arithmetic does not reconcile, do not use the disputed total as the headline metric.

6. Never silently combine mixed systems
- Do not add CallRail, GA4, Clarity, Looker, or CRM numbers together unless the data proves they are non-overlapping and cover the same period.
- Do not treat GA4 key events as enquiries unless the client has explicitly configured them as the enquiry definition.
- Do not use Clarity smart events as headline enquiry totals.

7. Keep labels and totals consistent across the report
- The same headline metric must match in KPI cards, baseline tables, summary copy, and source-mix commentary.
- If a figure is partial coverage, say so in both the label and the note.

8. Show formulas transparently
- Every rate must state numerator, denominator, source system, and date range.
- If no safe numerator exists, use `Not safely calculable` rather than guessing.

9. Always include AI traffic if present
- Add AI source rows when evidenced.
- Minimum fields:
- Source/domain
- Sessions
- Attributable enquiries if available
- Caveat if attribution is directional only

10. Final pre-send checks
- No emojis.
- No unresolved placeholders.
- Report date and period match the source data.
- Headline total is safe, reconciled, and correctly labelled for the available tracking setup.
