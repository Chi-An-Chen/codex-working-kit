---
name: clarify-ambiguous-requirements
description: Resolve ambiguous or conflicting requirements when different readings would change the outcome, scope, or acceptance test. Use for unclear goals buried in rough notes or dictation. Skip clear requests, even long ones.
---

# Clarify ambiguous requirements

Read the original request and its corrections before acting. A long prompt, an unfamiliar term, or an unspecified implementation detail alone is no reason to pause.

## Recover the intended outcome

Express the desired change in terms the user could observe. Separate explicit constraints and decisions from symptoms, guesses, examples, and proposed fixes. Respect required methods. Keep details that narrow the problem, including exceptions, negations, timing, and unsuccessful attempts. Honor a clear correction. Flag a contradiction if it still matters.

If different readings would lead to different work, identify what would distinguish them. Check the most direct available evidence, such as a failing example, a trace, the relevant code, or the original data. Use domain terms to make the distinction precise and explain them in the user's language. Keep inferred causes tentative until tested.

## Choose a useful test

Identify the gap a specialist would check first. Pick an observable success criterion and what must stay true. A stronger target can be useful when the current measure misses the goal. Ground it in a baseline and label it as a proposal. Preserve the user's acceptance criteria and scope. Avoid invented thresholds and unrelated features.

## Continue at the requested level

If a reversible assumption is enough, state it briefly when useful and proceed. If a consequential choice remains, give a short plain-language interpretation and ask the question whose answer changes the decision. Continue independent work. For a request to clarify, plan, or rewrite only, stop at that deliverable. For authorized implementation, carry the clarified task through verification without a routine approval loop.

## Examples

### Ask when the answer changes what gets deleted

> Add a button to remove a photo from an album. I want the photo gone.

Check how the app handles photos shared across albums. If the intended behavior is still unclear, ask, “If the same photo is in Travel and Favorites, should removing it from Travel leave it in Favorites and your library?” Keep the original safe while the choice is unresolved.

### Test a specific symptom before changing the design

> Make the character jump higher. Actually, the height is fine. When I press jump just after running off a ledge, nothing happens.

Honor the correction and keep jump height unchanged. Check whether the game accepts a jump just after the player leaves the ground. Game developers call that brief grace period *coyote time*. Compare inputs just before and just after the edge. If a grace period already exists, check whether the game registered the input before proposing a longer window.
