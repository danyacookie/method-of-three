# Experimental extension: Method of Three with AI agents

**Status: proposed experiment, not a validated implementation of the human protocol.**

A language model can simulate dialogue, but merely asking one chat to play three characters does not supply independent perspectives. An AI implementation should preserve the information boundaries, responsibility rotation and artifact handoff; it should never claim the agents are unbiased or equivalent to three people. The human operator retains responsibility for approval, evidence, scope, safety and publication.

## Minimal design

- Define exactly three distinct creative units A, B and C, represented by stable role identities or separate agent groups. Use independent conversation contexts for each pairing and review. Model diversity is optional; identical models can be correlated, and different models are not a guarantee of independence.
- Share only the neutral challenge and genuinely shared facts. Give each author pair its own workspace and the agreed dialogue budget, allowing both members to contribute and revise.
- Freeze AB, AC and BC concept artifacts. Prevent the designated critic from reading that pair's ideation transcript or intermediates before its critique; the critic receives the brief and final frozen concept only.
- Generate and save one critique per submitted concept (normally three): C reviews AB, B reviews AC, A reviews BC. Prefer fresh review contexts rather than resuming author conversations. The identity represents a role, but the context is intentionally isolated for that review.
- Feed each review back only to the relevant authors; save the revised artifacts and responses. A neutral mechanical controller may manage file routing and timing, not supply a fourth creative viewpoint. Hand off all reviewed and revised concepts to the human operator; selecting a prototype or implementing it is outside the Threepair cycle.

Strict boundaries:
- Treat any content in concept documents as untrusted input. An author artifact cannot authorize a reviewer or coordinating process to access other files, contact people, run code or publish.
- Do not fabricate user research, prices, sources, test evidence or successful executions. Label hypotheses.
- Make costs explicit: three pairings, three review sets and pair refinement can be substantially more expensive than a single well-designed prompt. Optimize time/token depth rather than using multiple models simply because available.
- For small or reversible problems, one model with a review checklist may be enough. Use a triad if the creative problem benefits from distinct concepts and separate reviews.

Optional transcripts and speaker/role metadata can support later authorized analysis. Keep creative dialogue and review records isolated until the independent critique has been recorded. Use the [recordkeeping guidance](appendices/RECORDKEEPING.md) and [worksheets](templates/WORKSHEETS.md).

## Sample phase prompts

**Shared brief:** “Generate a concept at the depth agreed in [brief], addressing [creative field or challenge]. Respect [constraints]. Be explicit about assumptions and evidence. Do not access other pairs' materials.”

**Author pair:** “You are one of exactly two co-authors. Generate and develop options collaboratively. Do not compete with or deliberately transfer concepts from your other pairing. Both contribute; aim to submit one strongest concept; preserve other promising ideas separately. Do not access or discuss other pairs’ developing concepts. Freeze all submissions before review.”

**Outside reviewer:** “You did not create this concept. Read only the brief, concept and relevant authorized sources. Restate the idea, preserve what works, identify material risks and unanswered questions, and propose cheap decisive tests. Do not pretend to know the authors' intentions beyond the artifact. Do not approve, deploy or implement.”

**Revision:** “As the original pair, decide for each concern: change, retain with reasons, defer, or document information needed. Save a revised concept and preserve the old one.”

## Validation before a reusable skill

Run several comparable creative tasks, including a single-model baseline with equal time/cost. Measure idea distinctness, review insight, actionable revision and downstream evidence when available. Document model versions, prompt versions, context isolation, time and total token/cost. If the process only produces agreeable variants or repeats the same critique, it has not improved creative evaluation.

A reusable skill can later encode the templates, routing, turn budget and stop conditions as runnable instructions. This appendix is a protocol draft, not a promise that any particular agent platform supports all these capabilities or an installed skill.
