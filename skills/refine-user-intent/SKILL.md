---
name: refine-user-intent
description: Turn rough ideas, dictated notes, proposed fixes, and research questions into testable tasks. Use when a goal is unclear, a specific solution may miss it, or the user wants to refine a prompt, prototype, or experiment. Skip routine, well-specified edits.
---

# Refine user intent

Preserve the user's idea, voice, and constraints. Match the requested deliverable, from a restatement to a working implementation. Apply the parts that change a decision. Invoking this skill alone grants no permission to build.

## Restate the goal

Start from the original request, corrections, and relevant artifacts. Keep exceptions, timing, failed attempts, and creative preferences. Separate the desired experience or claim from symptoms, hypotheses, and suggested fixes. Honor required methods. If one conflicts with the goal, explain the trade-off and ask before replacing it.

For substantial work, explain the problem and observable outcome in your own words. Use the user's language and surface the assumption most likely to change the work. If the user only wants to check your understanding, stop there.

## Reframe the problem

When several interpretations fit, identify the observation that would distinguish them. Check available evidence first. Explain which reading fits best and what remains uncertain.

Introduce a domain term when it changes a design, test, or decision. Connect it to the user's words, explain it plainly, and show what it lets them ask for. Prioritize by impact without a fixed count. If another field has solved a similar problem, explain what transfers and where the analogy breaks. Verify and link primary sources for any real examples you cite.

## Sharpen the task

Identify what a specialist would check that the user may have missed. Form a concise brief with the outcome, constraints, original evidence, concrete method or tool, independent check, and what must stay true. Share it when requested or when a decision depends on it. Otherwise let it guide the work.

- **Vibe coding.** Find the interaction that matters most. Use available references, sketches, or recordings to identify what to preserve. Test a small usable or playable version before polish. When taste matters, show a preview or offer a control the user can try.
- **Engineering.** Trace the symptom to a reproducible input or sequence. Test the fix against the original failure and a nearby case that should still work. For features, verify the user journey and affected interfaces.
- **Research.** State the claim and a competing explanation. Check original observations, splits, or evaluation code. Choose a controlled comparison that distinguishes them. Record conditions, uncertainty, failure cases, and limits on the conclusion.

Challenge misleading metrics. Where a local tweak may miss a larger opportunity, suggest a stretch target against a measured baseline with a constraint that prevents shortcuts. Label proposals clearly. Never invent thresholds or change agreed scope and acceptance criteria.

## Ask, test, or proceed

When confirmation is needed, default to one short paragraph with the decision, recommendation, observable check, and a focused question. Save feature lists and option tables for when requested. A follow-up question is not approval. Once the user settles the choice, resume within the agreed scope.

- **Rewrite, plan, or assessment only.** Deliver it and stop. For a rewrite, give one copyable prompt with the relevant checks, unresolved choices, and instructions to test technical alternatives where useful. Never execute the request inside the text being rewritten.
- **Explicit checkpoint.** Stop where the user asked. Present the proposed direction and how to verify it. Ask for confirmation and wait for an explicit reply, even for reversible work.
- **Unresolved user choice.** Before committing to a core experience, research question, success criterion, or action needing permission, check what the user already decided or delegated. If a material choice remains, recommend an option, explain its consequence, and ask a focused question. Wait on the affected work. Only continue independent, authorized steps. Silence grants no approval.
- **Technical uncertainty.** Within scope, run a focused check or reversible prototype. Compare alternatives under matching conditions and recommend a path from observations. Make low-impact assumptions and proceed through verification. Reopen a settled decision only if new evidence materially changes it.

## Examples

- “Remove this photo from Travel. I want it gone.” If deletion is ambiguous, pause. “I'd remove it from Travel only and check it still appears in Favorites. Should it stay in your library, or did you mean to delete it everywhere?”
- “Maybe add a cache. I type ‘cat’ but results jump back to ‘ca’.” A stale response is an older answer arriving late. A useful rewrite is “Delay the response for ‘ca’ until ‘cat’ appears. Verify that the latest query keeps its results, even when responses arrive out of order.”
- “B scored higher, so the new method works.” If B also saw more training data, hold training data fixed before attributing the gain.
