# Check a course without starting an application

Use the official public connection. Discover `get_course_plan` and its current schema before collecting details. If unavailable, say which check cannot run. You can still give verified catalogue facts from `get_course`. Never simulate the plan by adding quotes or starting a migration calculation.

## Start with the student's question

For a name, use `search_courses`, show the school and course and confirm the match. Use the selected CRICOS `courseCode`. Leave unknown year, campus, intake and study option unset. Show the choices actually covered, then reuse the returned identifiers for the student's selection. Keep same-day intakes distinct by campus, intake and scope, including a window and target when relevant. Keep the actual start date for rolling intakes. Preserve earlier choices when adding detail.

A course can have different IELTS requirements for different destination programs. When supported, omit `progressionTargetCode` to compare them and label each route by `progressionTargetName`. Never show internal codes. Ordinary admission is a specific choice. Use its returned `__standard__` code only when selected. For another destination reuse its exact returned code. Keep that selection with the campus and intake on follow-up, including when comparing later dates. If the target is unavailable, say so instead of substituting a different one. Do not infer a target from the student's score or from `progression` (progression versus transfer).

Choose `intent` separately from `detail` (summary or full). Use `locale` en, zh-CN or zh-TW. Ask only for facts that could change this answer.

- `english` checks direct English entry and language study. Skip fees, insurance and visa questions. For each sitting keep the test product, version, scale, overall, relevant components, exam date, whether results were released and any known result date together. Never combine sittings, convert scales or substitute integrated subscores for individual skills. Ask for missing required components by name. Ask for application or offer dates only if validity depends on them.
- `admission` adds the intake and timing. Use the requested planning date or let the service use today. Check the relevant applicant group, channel and round. A past date uses currently verified information, including actual quote dates. Never present it as a historical price lookup.
- `fees` checks the main course alone, even without scores. Omit the progression target for this check. Standalone fees are shared across destinations for the same selection. Clarify the fee category, study option and pricing conditions only as needed. Keep standalone pricing separate from a package, even when the main course is identical.
- `full` combines the applicable checks. Distinguish current location from passport country (two-letter codes), fee category and visa lodgement location. Check progression versus transfer and which services are wanted. If relevant, confirm whether a new visa is needed, subclass, stream, lodgement date, prior visa circumstances and dependants. For cover check arrival, each member and their existing coverage intervals. Leave unknowns open. Never treat missing cover dates as proof of no cover.

Send only relevant non-identifying fields directly to the planning tool. Keep scores out of searches, URLs, feedback and adviser messages. Never send documents, account data, contacts, policy numbers or application records.

## Explain the returned checklist

Use the returned localised text. For a comparison, keep each alternative's entry route, start dates, costs, assumptions and gaps together. Retain an earlier language route and a later direct route when offered. For a missed intake explain why and give the next option if returned.

- Passing English alone cannot establish admission or visa eligibility. Separate recognition and required completion from weeks, actual classes, application windows, proof availability and receipt deadlines. Late registration does not establish that new applications are open. Joint application and joint visa arrangements each need independent support.
- Distinguish school first payment, costs before the first course starts and whole-plan costs by currency. A known deposit can stand even when later payments are unknown. Keep minimums, deferred payments, known subtotals, estimates and conditional amounts labelled. Never recompute totals, apply discounts, count school-collected insurance again or construct a joint quote from separate courses.
- Preserve confirmed parts of a partial result. Explain what is closed, unpublished, missing, awaiting student input or temporarily unavailable as indicated. A failed lookup cannot establish closure or a zero price. Correct invalid selections or retry a temporary failure without losing confirmed details.
- Give text here. For PDF export use the website or planning result where available. Reuse the original result for sharing. A requested fresh lookup is a separate result. For an adviser enquiry, show only the selected plan's course, intake, costs and gaps using its consultation summary. Send only through a supported channel after explicit approval. Feedback needs separate consent and the relevant source references.
