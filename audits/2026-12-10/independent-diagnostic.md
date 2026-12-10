# Proposed independent diagnostic — Dispatch Board

## When to administer

This assessment is optional. Consider it after text-first Engineering Discovery and a review of the available real-work evidence. Administer it only when all three conditions hold.

1. Discovery identifies a specific unanswered question about frontend execution, cross-layer judgment, or a release decision. The answer could change the primary or secondary learning focus or resolve a concrete readiness question.
2. A shareable real-work artifact or walkthrough cannot establish the relevant capability. For example, the only evidence is a guided answer, individual contribution cannot be separated from the team's, or an artifact and the learner's account leave a material point unresolved. If comparable recent work establishes learner ownership and demonstrates behavior and verification, use that evidence and skip the diagnostic.
3. The selected route can supply the missing evidence. Record the capability, the gap, the observation that would resolve it, and the decision that could change before scheduling a session.

For example, a team fix with passing CI may leave the learner's independent regression-test design unverified. If that would change the agreed learning focus, select the implementation route and capture the learner's own investigation and regression check. An unfamiliar review diff can instead establish review judgment when the available evidence shows participation but no attributable findings.

## Administration

This is a proposed candidate brief. Prepare the runnable starter and examiner fixtures only when the criteria above are met. Arrange the delayed variant if a follow-up is warranted. Use one sitting of about 75–90 minutes in an existing slot. Share the selected route and its criteria before work begins.

The candidate can use the editor, local commands, browser tools, and official documentation. During the independent section, work without coaching or generative AI. The assessor may clarify stated behavior or restore the environment. Save the first attempt before any feedback. If the candidate requests implementation help, record where the independent attempt ended and continue any coaching as a separate session.

## Candidate brief

Dispatchers use a web dashboard to find and open work items. The dashboard has two saved views, **Mine** and **Team**, and supports a text filter. The active view and text are visible in the interface. The API returns a result count and a page of work items. Two hours after the latest release, support reported that some users see a result count or rows that disagree with the selected view. One dispatcher using the keyboard reported losing their place during a refresh. Other users described the board as slow when moving between views.

The board is already in use. Existing users must be able to keep working during a rollout. The first change has a small review window. The API is shared with a second client and its current public request/response shape must remain usable for that client. Dispatchers should see the current view's results or a clear pending, empty, or unavailable state. A user's filter and selected view should remain intelligible during recovery. The service defines which work items each account may access.

Initial observations are below. They come from separate sessions. A support report establishes the observed symptom and may omit causes or steps.

| Report | Observation |
| --- | --- |
| Support case A | A dispatcher selected Team, then Mine. The Mine tab stayed selected. The user reported that rows changed twice over the next second. |
| Support case B | After an unavailable response, the user kept the same view and repeated the search. A comparison export later showed the expected items for the same account and filter. |
| Keyboard report | A user moved through the filter and the results by keyboard. After a refresh, the user could no longer tell where keyboard navigation would resume. |
| Release dashboard | Requests still succeeded at roughly the previous rate. Time to usable results varied across sessions. The customer report volume is too small to tell which users are affected. |

The assessment packet should supply a small Vue/TypeScript starter with local API fixtures, a short contract and role description, a mixed set of request traces, a reproduction command, and the existing checks. Seed synthetic data with at least two roles, multiple views, and a brief failure case. The review route also receives the baseline and a focused proposed diff. The assessment uses only synthetic or authorized shareable data.

### Shared investigation

1. Read the packet. State your assumptions, your expected behavior, and your first hypothesis. Choose an observation or experiment that would change your mind. Record what you found.
2. Identify what is known about impact, which reports your evidence explains, and which reports remain open. Explain how you distinguished failure mechanisms using the supplied evidence or your local investigation.

### Implementation route

Make the smallest reviewable change that addresses the highest-priority issue you can substantiate. Supply a regression check and record the results before and after the change. Explain how you chose the test level, how you verified existing behavior, and what remains outside your patch. Include a focused keyboard check if the change touches navigation or refresh behavior.

### Review route

Review the proposed change as if the author were about to merge it. Submit prioritized comments with locations or reproduction steps, include one recommendation about merge readiness, and describe the first follow-up you would request. Identify one risk that needs local verification and run a focused check where the fixture supports it. If the session also samples responsible AI practice, the supplied diff may be agent-generated. Document how you established which claims about the change were trustworthy.

### Delivery and communication

Write a short handoff for Product and Engineering. Include customer impact as currently understood, the change or review decision, one alternative considered, evidence, rollout or mitigation, what to watch, and what would lead you to change course. State one question you would resolve with the team before expanding scope. Attach your diff or review, a compact record of commands and outcomes, and the relevant trace or reproduction notes. Clearly label any unfinished work.

## Follow-up conditions

The assessor asks one neutral follow-up after preserving the initial submission. At an agreed delay, the assessor can supply a fresh context with different surface symptoms and ask for a short prediction, verification step, and decision. Keep this follow-up distinct from coaching and record its conditions separately. The assessment uses stable criteria for correctness, causal reasoning, verification, trade-offs, and communication. Its results apply to capabilities sampled by the submitted evidence. [Proposed assessment method](curriculum-and-progression.md#assessment-methodology-review)
