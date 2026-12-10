# Curriculum effectiveness, assessment, and progression

[Executive audit](README.md) · [Competency matrix](competency-and-readiness.md) · [Proposed diagnostic](independent-diagnostic.md)

## Curriculum coverage and gap analysis

The design is oriented toward judgment. The strongest example starts from a real product constraint, asks who owns the rule, compares feasible experiences, and anticipates stale data and recovery. The Day 1 checklist can help a learner prepare. Its completed example gives away the decision and therefore serves as instruction. The repository does not yet show that this reasoning transfers into a new situation or survives implementation constraints.

| Exercise format | Current quality and depth | Minimum worthwhile addition |
| --- | --- | --- |
| Realistic engineering scenario | One genuine workplace case has ambiguity, multiple client surfaces, and recovery. The response was guided and the case stops at a proposal. | Preserve the smallest shareable evidence packet across decision, implementation, verification, delivery, and follow-up. A sanitized walkthrough and credible constraints are enough to start. |
| Architecture decision | D-001 includes context, alternatives, rationale, and reconsideration triggers. There is no defense, acceptance, or outcome. | Defend a bounded decision under a changed constraint. Record the consequence after implementation and revisit one assumption. |
| Debugging challenge | An optional overlapping-request scenario is outlined. The sibling has guided local debugging, including a spaced check. The Growth Lab has no trace-led frontend submission. | Give symptoms and a runnable unfamiliar fixture. Capture the first hypothesis, a falsifying experiment, proof of the regression, and post-fix behavior. |
| Code review simulation | Review is a desired capability and appears as a checklist prompt. There is no diff or review record. | Supply a small, realistic diff with mixed impact. Collect review comments in priority order and an author response. This can also sample review of agent-generated code. |
| Legacy improvement | Refactoring is part of the operating model. The project has no preserved change to an existing frontend feature. | Give existing consumers, behavior constraints, and limited change budget. Ask what belongs in the first PR and how behavior is preserved. |
| System design interview | Architecture Defense and Hard Interview are described. No structured prompt, timebox, submitted design, or feedback exists. | Use one targeted design defense at a project milestone. Provide load, consistency or delivery constraints and a single change request. Evaluate the rationale with artifacts. |
| Incident response | The named mode has a sensible observe-to-prevent sequence. There is no packet, mitigation decision, incident communication, or outcome. | Use a short staged timeline from a released or synthetic feature. Assess evidence use, no-regret actions, recovery checks, and the quality of the first status update. |
| Technical communication | The real case proposes a conversation with Product. Day 1 gives a clear message pattern. There is no inspected stakeholder decision or feedback. | Ask for a short decision or incident update for a specific audience. Give a realistic objection and observe how the learner revises it. |
| Independent assessment | Discovery, no-hint interview intent, generic levels, and an optional probe exist. There is no task-level rubric, first-attempt checkpoint, assessment packet, or independent result. | Use one post-discovery diagnostic when a high-value claim remains uncertain. Preserve the initial artifact and separate assistance from performance. |
| Delayed knowledge retrieval | Changed-context rechecks are required in principle. The Growth Lab has no scheduled or executed example. The sibling queue has spaced results and pending checks, including guided repeats. | Agree one retrieval date and a changed case when an evidence item closes. Record delay, prior exposure and assistance where it matters, and whether the learner moved the principle into action. |

Reference material is in the [Growth Lab operating model](../../README.md), [Day 1](../../daily-revision/day-01-foundations.md), [Growth Ledger](../../growth-ledger.md), and [Full-Stack review queue](../../../full-stack-ai-engineering-lab/REVIEW_QUEUE.md).

**Coverage priorities.** Close runnable evidence gaps for JavaScript/TypeScript, browser behavior, UI state and contracts, and testing through one representative frontend feature. Sample accessibility and measured performance when they are material to that feature. Use a subsequent real release or synthetic extension to sample review, maintainability, CI/delivery, observability, and incident communication. Keep CS, design patterns, and larger system design available when a demonstrated problem or role signal calls for them. This sequence samples several competencies with the same artifacts and reserves deeper assessment for the selected focus areas.

## Assessment methodology review

### Keep the core method and strengthen the measurements

- **Construct validity.** Require a decision, runnable behavior or operational evidence, and an explanation of why it holds. Score the behavior of interest using an artifact suited to it. A terminology answer establishes vocabulary. A small code patch can demonstrate technical execution. Repeated delivery with colleagues is necessary for strong ownership and influence claims.
- **Use evidence dimensions separately.** Record authenticity of context, individual attribution, assistance, task novelty, correctness, and transfer. The ledger's evidence ordering is a useful heuristic. A guided production decision has high realism and limited independence. A delayed independent probe can supply both independent and retention evidence. A team's successful release establishes a team outcome until the learner's role is corroborated.
- **Separate discovery, assessment, and practice.** Discovery is text-first, one question at a time. A diagnostic follows only where discovery leaves a decision-relevant evidence gap. Capture the first attempt before hints or feedback. If help becomes material, freeze the attempt, label the next phase Guided, and use a fresh task for a later independent observation. Hard voice interviewing belongs at the milestones already described in the ledger.
- **Make results comparable.** Pin the starter, environment, constraints, and task version. Supply the same baseline and neutral clarifications. Allow official documentation, local editor support and browser tools. Record resources and assistance. Keep criteria stable across variants and note any changes in difficulty or scenario access. For a consequential claim, seek a second independent observation or a second reviewer on the same anonymized artifacts using the same rubric.
- **Measure retention separately.** A changed case after an agreed delay tests whether the learner can reconstruct and apply the reasoning without the original prompt or feedback. Start with a focused follow-up in roughly 1–2 weeks as an operational default. Adjust around relevant real work and record any exposure. A missed appointment or setup failure leaves the capability unobserved. Retrieval research supports delayed and transfer checks, while the proposed timing is a practical Lab choice. [Butler, 2010](https://pubmed.ncbi.nlm.nih.gov/20804289/)

### Proposed evidence anchors

Record one finding per observed dimension. Use **unobserved** when the attempt did not sample the dimension, **observable shortfall** for a specific important error, **guided demonstration** when material help was required, and **independent demonstration** when the evidence holds under the stated conditions. Add delayed transfer and real-world corroboration as separate evidence attributes. These descriptors supplement the existing ledger scale. A one-off independent performance cannot by itself meet the ledger's repeated senior evidence standard.

| Dimension | Observable anchor for a credible independent demonstration |
| --- | --- |
| Correctness and safety | Checks behavior against the stated contract. Demonstrates important normal and failure behavior, identifies unresolved assumptions, and addresses any serious risk material to the task. |
| Causal reasoning | Makes a prediction, inspects relevant evidence, tests an alternative explanation, and connects the accepted explanation to observations. |
| Verification and judgment | Chooses a check capable of failing for the relevant defect. Explains why that test level and change scope fit the risk and which residual risk remains. |
| Design and operational reasoning | Compares feasible options against constraints, includes a rollout or mitigation decision where appropriate, and specifies a signal that could change the decision. |
| Communication and contribution | Produces a compact explanation or review another engineer could act on. Distinguishes observations, assumptions, collaboration, and personally owned decisions. |

Correctness, depth, and assistance remain individually visible. A material integrity, privacy, or access-control issue within the scope caps the claim about safe delivery until it is addressed. Use a short record with task revision, date, environment, resources, first-attempt observations, help, artifact paths and reproduction, dimension findings, known limitations, and follow-up. Record the learner's own takeaway only after they give it. Avoid an aggregate score or readiness verdict from one case. [Existing evidence scale and discovery method](../../growth-ledger.md)

## Prioritized improvement backlog

| Priority | Proposed work | Dependency and completion evidence |
| --- | --- | --- |
| **P0** | At the next authorized learning session, reconcile the resume index with actual course completion and begin Engineering Discovery. | The sibling completion gate is verified. Record one ownership example, separate claims from inspected evidence, and name the unresolved question that would change the focus. This audit creates the recommendation only. |
| **P0** | Establish a repeatable record for direct engineering evidence. | Use the anchors above to capture a real-work artifact or an independent first attempt, assistance, and a justified evidence claim. Pin the task revision if using a lab assessment. |
| **P1** | Build the smallest usable frontend diagnostic fixture after discovery, if needed. | Select by evidence need. A second person should be able to run the baseline, replay the same symptoms, and grade the same candidate deliverables. Keep examiner-only variants and private verification separate from the candidate brief. |
| **P1** | Close one end-to-end Track A case. | Record individual contribution, meaningful alternatives, selected behavior, relevant tests, delivery or rollout evidence, and an observed outcome or a specific missing outcome. Use a synthetic equivalent if workplace details cannot be shared. |
| **P1** | Carry a short delayed transfer check to completion. | Use a changed context inside an existing slot or project task and preserve the first response and delay. Keep the learner's reasoning before hints. |
| **P2** | Sample review, legacy change, architecture defense, and incident communication at relevant milestones. | Reuse the same feature or a small unfamiliar derivative. Completion is a prioritized review, justified change sequence, and a decision or incident note grounded in evidence. |
| **P2** | Calibrate role targets and reforecast dates during evidence reviews. | Maintain a small shortlist with location and recurring requirements. Revisit the full-stack AI timeline at a technical milestone. Any React or algorithm practice requires repeated evidence from realistic targets and an explicit opportunity cost. |

## Recommended progression roadmap

| Stage | Focus | Exit evidence |
| --- | --- | --- |
| **Start at the next Growth Lab session** | Resume with the existing text-first discovery, one question at a time. Begin with one real feature or incident and probe the decisions and the learner's scope. Continue Phase 1 with its owning Lab. | Separate corroborated work, self-reported experience, and unknowns. Identify the missing observation most likely to change the development plan. |
| **After discovery** | Select one primary capability, one secondary capability, and maintenance through real work. Use the conditional diagnostic only if a concrete gap affects the choice. | A recorded rationale and one first-attempt artifact, or comparable recent real-work evidence. Reconsider the provisional async and testing choices against what the learner actually demonstrates. |
| **Next applicable delivery** | Develop the two selected capabilities through one owned frontend change. Connect requirement, decision, verification, release, and observed outcome. Use a justified sibling feature if it supplies the right problem. | Evidence of a learner-owned design or fix and meaningful verification. Even when a production outcome is unavailable, record what was observed and why the remaining follow-through is pending. |
| **After a delay and a change in context** | Retest the mechanism or decision where the surrounding context and symptoms differ. Reassess the focus from the result. | Reasoning before help and a new observable action or artifact. Retain Unknown for untested areas and reserve remedial time for demonstrated issues. |
| **At a project, defense, or application milestone** | Practice written decisions and technical defense first, then use hard interview mode when appropriate. Gather a second real example of ownership, maintenance, or influence. | Frontend claim backed by more than one defensible contribution. Frontend-heavy full-stack and AI claims require the owning Lab's respective tested and deployed evidence. |

The sequence can fit into existing work and planned study capacity. Use short diagnostic and recheck segments where a relevant delivery cannot answer the question. The sibling Lab's automation, backend slice, and flagship remain in their recorded order. [Current Growth Lab handoff](../../CURRENT_STATE.md) · [Full-Stack execution plan](../../../full-stack-ai-engineering-lab/ROADMAP.md)

## KEEP / INCREASE / REDUCE / ADD

| Decision | Curriculum and operating practice |
| --- | --- |
| **KEEP** | Real work first, one primary and one secondary capability, text-first discovery, honest assistance labels, changed-context reassessment, and technology adoption justified by constraints. |
| **INCREASE** | Direct inspection of sanitized artifacts and outcomes. Document frontend runtime predictions, measure-before-change checks, regression evidence, review feedback, and personal decision ownership. |
| **REDUCE** | Duplicate teaching of Python, SQL, backend delivery, AI evaluation, and repository ceremony across the Labs. Reduce immediate repeat drills after guided fixes, speculative framework switching, date-driven promotion, and interview trivia. |
| **ADD** | A rubric with anchored observations, one verified end-to-end case, and role/location tracking. Prepare a runnable case, save the first attempt, and arrange a delayed variant if an independent diagnostic is warranted. |

## Division of responsibilities

| Area | Senior Engineering Growth Lab | Full-Stack AI Engineering Lab | Boundary and reuse |
| --- | --- | --- | --- |
| Core curriculum | Frontend/browser/JS/TS depth, applied CS, transferable architecture, system design, technical judgment, team influence. | Python, SQL/Postgres, FastAPI/backend, provider orchestration and AI product implementation. | Use one implementation home. Import source, observed behavior, attribution, assistance, and limits as needed. |
| Contracts, testing, and debugging | Consumer compatibility, browser failure states, cross-layer strategy, regression placement, and role-relevant independent diagnosis. | Build provider/service contracts and tests, automate deterministic verification, debug its runtime, and operate its own pipeline. | Review one contract and test suite across both perspectives in a real integration. An independently written test can support a broader claim if its scope and rationale were observed. |
| Delivery, security, reliability, and architecture | Compare alternatives, review decisions, assess frontend trust boundaries and release safety, and evaluate incident communication across systems. | Implement service controls, migrations, CI, deployment, logs/traces, model evals, and recovery. Own its repo and project decision records. | Keep implementation and operational source evidence where the system lives. Reuse the same milestone for broader review. |
| Product frontend and responsible AI use | Owns transferable UI architecture, accessibility/performance judgment, code review, and verification of agent-generated work. | Ships the Vue/Quasar consumer and AI-product behavior, including output provenance, streaming/recovery, evaluation, and cost controls. | Use one product UI. The Growth Lab assesses the relevant engineering decisions from that slice without assigning another similar frontend project. |
| Interviews and career | Owns broad SWE discovery, senior readiness, target-role calibration, and defensible external CV/LinkedIn/application claims. | Owns technical project defense, portfolio facts, and its Full-Stack AI stage gates. | Hold one flagship defense. Reuse the evidence in broader interview preparation. Practice duplicate interviews only where assessment goals materially differ. |

Overlap is appropriate when the same feature yields distinct observations. It becomes redundant when both Labs teach the same verification, contract, refactoring, CS, or delivery lesson or require parallel artifacts for the same claim. Use the owning Lab for implementation. Use this Lab for transfer, judgment, and broader career interpretation. [Growth Lab coordination](../../README.md#cross-project-coordination) · [Full-Stack roadmap](../../../full-stack-ai-engineering-lab/ROADMAP.md)

### Proposed Cross-Project Handoff

**Observed gap.** Independent tracking of source input, provider response, and persisted data is unverified. The most recent debrief still mixed source and response data.

**Evidence.** F4 reproduced a correct known-deadline comparison for two fixtures after assistance. F2 required a prompt when explaining a different resource boundary. These observations support checking the reasoning on a genuinely changed input.

**Why it matters.** A pipeline can pass a structural check while saving content that misrepresents the source. Technical judgment requires knowing which facts each boundary can establish.

**Suggested practice.** Use the existing Phase 1 integration and its queued changed-context verification. Capture the learner's flow and decision on an unusable response before coaching, then verify the learner-owned behavior at the existing milestone. [Action-list record](../../../full-stack-ai-engineering-lab/learning-records/0020-phase1-action-list-contract-guided.md) · [Existing review queue](../../../full-stack-ai-engineering-lab/REVIEW_QUEUE.md)
