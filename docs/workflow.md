# When to ask, test, or go ahead

[Home](../README.md) · [Setup](setup.md)

I keep general expectations in [AGENTS.md](../AGENTS.md). The [skill](../skills/clarify-ambiguous-requirements/SKILL.md) helps when two readings of a request would produce different results. These original examples show what a useful response can look like.

## Ask when a choice could cost someone a photo

> Add a button to remove a photo from an album. I want the photo gone.

Check the app's existing actions and labels first. If the scope is still unclear, ask one concrete question.

> A photo is in both Travel and Favorites. If you remove it from Travel, should it stay in Favorites and in your library?

If the answer is yes, the button can say **Remove from album**. A test can add one photo to both albums, remove it from Travel, and verify that Favorites and the library still contain the original. Until the user resolves the choice, keep the photo intact.

## Turn a player's description into a test

> Make the character jump higher. Actually, the height is fine. If I press jump just after running off a ledge, nothing happens.

The correction matters. Keep jump height unchanged. Game developers call the short window in which a player can still jump after leaving a platform *coyote time*.

Try pressing jump just before the edge and again just after it on a separate run. Check when the game receives the input and when it stops treating the character as grounded. If the game already allows a grace period, a missed input could explain the symptom. Changing jump height would leave that problem in place.

## Reproduce a search bug before adding a cache

> Search feels slow. Maybe add a cache? When I type “cat,” the right results appear for a moment, then I see results for “ca” again. Reproduce it and fix it if you can.

The order of events gives you a test. Delay the response for “ca” until after the response for “cat.” If the older response replaces the newer one, check how the app decides which results it can display. Verify that the results still match the current input after both requests finish.

## Set an ambitious goal with a clear limit

> Cut the time it takes to open a photo album in half. Use the same phone, network, and photos. Keep the thumbnail quality. Give me a plan only.

In Plan Mode, define what “open” means before comparing runs. For example, measure the time from tapping the album to seeing the first screen of usable thumbnails. Compare the same album under matching cache conditions. Record image quality alongside timing. If the target looks out of reach, explain which measured costs limit the improvement.

## Skip clarification when the task is clear

> Change the sign-in button label from “Submit” to “Sign in.” Keep the same behavior and verify that pressing Enter still submits the form.

The change and its acceptance test are already clear. Make the edit and check keyboard submission.

## Inspiration

Lauren Tan's pstack skills influenced this workflow. [In your own words](https://github.com/cursor/plugins/blob/main/pstack/skills/in-your-own-words/SKILL.md) checks the goal, [Reframe](https://github.com/cursor/plugins/blob/main/pstack/skills/reframe/SKILL.md) connects everyday language to domain terms, and [Sharpen](https://github.com/cursor/plugins/blob/main/pstack/skills/sharpen/SKILL.md) asks how a specialist would verify the result. Her [post on ambitious prompts](https://x.com/poteto/status/2126754224843473374) inspired the performance example. The skill runs independently of pstack.
