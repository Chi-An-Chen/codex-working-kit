# From a rough idea to a task you can check

[Home](../README.md) · [Setup](setup.md) · [Skill](../skills/refine-user-intent/SKILL.md)

The same idea can call for different answers. Ask for a rewrite and you get a prompt to review. Ask for a build and Codex can test technical assumptions while you retain control over product and research decisions. The examples below illustrate the difference.

## Test the feel of a game before polishing it

> I want a tiny phone game where you slide under awnings with one thumb just before the rain hits. I want that “phew, made it” feeling. Show me what you'd build and wait for me to confirm.

**A useful first reply**

> You want the player to feel a narrow escape using one thumb. I'd start with one street, one awning, a warning flash, and an instant retry. I'd make the warning time adjustable so you can try a forgiving version and a tighter one. We can test that reaching cover in time keeps you dry. You decide which timing feels fair. Should I build that first playable version?

Stop here. The request sets a checkpoint **before** making a prototype. If the user approves, build that interaction, check both sides of the timing boundary, and use their playthrough to guide the next change. A short recording can pinpoint whether the warning feels late or the character responds slowly.

## Test a suggested fix against the reported bug

> Search feels slow. Maybe add a cache? When I type “cat,” the right results appear, then I see “ca” results again. Reproduce it and fix it if you can.

A slow request and a **race condition** call for different tests. A race condition means the result depends on which operation finishes first. Here the older response may be overwriting the newer one.

**A refined task**

> Inspect the search component and the order of requests and responses. Use controllable test responses to finish “cat” first and “ca” last. If the display reverts, fix how the view decides which response may update it. Verify the latest results in both arrival orders and after clearing the input. Keep existing search history behavior intact.

The user authorized a fix. A local test can settle the technical question, so there is no need to ask them to pick a caching library.

A neighboring field offers a clue. [Real-time media transport](https://www.rfc-editor.org/rfc/rfc3550#section-5.1) uses sequence numbers to recover sending order. Search can also track order, but only the latest request should control the current results. In React, [the official data-fetching example](https://react.dev/reference/react/useEffect#fetching-data-with-effects) shows how to ignore obsolete responses. Check the actual framework before choosing a technique.

## Check which research claim the comparison supports

> Method B scored two points higher than A. We also doubled the training data. Rewrite this as a research prompt. Don't run the experiment.

**A copyable prompt**

> Assess whether changing the method accounts for the score difference. Inspect the original run configurations, dataset versions, splits, and scoring code. Check that the comparison uses the same held-out examples and no training overlap. Compare A and B on the same training data under matched evaluation conditions. Use an existing matched run if available. State what still differs, report uncertainty and representative failures, and distinguish observed gains from evidence about their cause. If a matched comparison is unavailable, propose the smallest missing comparison and explain which conclusion remains unsupported.

The skill stops after the rewrite. If instead asked to execute the study, use evidence to settle technical choices. If the team has yet to decide between comparing methods at equal cost and comparing the strongest configuration of each method, ask which claim the study must support before spending the budget.

## Decide when to pause in everyday tasks

| Request | Decision |
| --- | --- |
| “Remove this photo from Travel. I want it gone.” | If the scope is unclear, ask whether the original should stay in Favorites and the library. Wait before making a change that could delete it. |
| “Mute all shopping notifications. Actually, keep delivery updates. Just stop sale alerts.” | Check for separate switches. If available, mute only sale alerts and verify deliveries remain enabled. If the only switch disables both, leave it alone and explain the constraint. |
| “Change Submit to Sign in and verify Enter still submits.” | The behavior and check are clear. Make the edit directly. |

## Ambition with limits

> Can we cut the time to open an album in half on the same phone without reducing thumbnail quality?

Agree on an observable finish line, such as the first screen of usable thumbnails. Establish a baseline with the same album and cache conditions. Check image quality alongside speed. Report measured gains and the limiting step even if the target remains out of reach. A faster blank screen would miss the goal.

## Inspiration

In [xQc's conversation with Lauren Tan and Thariq Shihipar](https://www.youtube.com/watch?v=C3nuKQN_JUE&t=1915s), xQc imagined translating rough speech into a developer's vocabulary. The [advice about testing the fun part first](https://www.youtube.com/watch?v=C3nuKQN_JUE&t=1158s) informed the game example.

Lauren Tan's pstack skills inspired three parts of this independent skill.

- [In your own words](https://github.com/cursor/plugins/blob/main/pstack/skills/in-your-own-words/SKILL.md) makes the intended outcome visible.
- [Reframe](https://github.com/cursor/plugins/blob/main/pstack/skills/reframe/SKILL.md) connects everyday language to useful concepts and lessons from adjacent fields.
- [Sharpen](https://github.com/cursor/plugins/blob/main/pstack/skills/sharpen/SKILL.md) asks what a specialist would inspect, how they would work, and how someone else could check the result.

Her [post on ambitious prompts](https://x.com/poteto/status/2126754224843473374) inspired the album example. The examples here are original. No pstack installation is required.
