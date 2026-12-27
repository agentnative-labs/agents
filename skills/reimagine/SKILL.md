---
name: reimagine
description: "Explore structurally distinct UI prototypes and revisit rejected designs. Use for reimagine, 'baştan tasarla', 'farklı UI alternatifleri', 'bambaşka alternatifler göster' (show completely different alternatives), or 'tekrar dene' after a design rejection. Skip routine polish and bug fixes."
---

# Reimagine

Before every operation, read `REVIEW-POLICY.md` in this folder. If the file is missing, use manual. By default, start no UI or test session. This rule limits all the steps below.

Work in the user's language. Start from a single critical screen or flow. Scope, concept count and platform that the user states explicitly take priority.

## 1. Pick the kind of request

- New exploration or a fundamental rejection: by default, three independent working prototypes.
- "Change only B": keep A and C, and produce the new version of B separately. For narrow requests such as "make B's text bigger", fix only that detail.
- "Change it" during an active exploration: follow the stated scope; if the scope is unclear, keep the current attempt and produce new alternatives separately.
- "I like B": record it as a preference. "Apply B": if the round and version are clear, go straight to step 6. Do not change the main product on an ambiguous choice.
- If the user only wants ideas, stop at step 3 and present the comparison.

## Project memory

Project memory lives in `design/` at the project root (on a monorepo, the root of the app in scope).

- Create nothing up front. Read a missing `design/` directory or a missing file in it as empty.
- Create a file from `templates/design/` (relative to this skill's directory) only when you have something to write into it: a rejection goes to `HISTORY.md`, a round to `DIRECTIONS.md`, an approved rule to `DESIGN.md`, an explicitly stated lasting preference to `TASTE.md`, a pattern the user explicitly says they never want again (with its scope) to `ANTI-PATTERNS.md`, and so on.
- Put into `PRODUCT.md` only information that can be verified from the repository, with its source paths, and do not copy example preferences into the memory files.
- Create `design/REVIEW.md` only when the user asks to change the project's default review mode. A missing file means manual.
- Append to the skill's own files (`HISTORY.md`, `DIRECTIONS.md`, `DESIGN.md`, `TASTE.md`, `ANTI-PATTERNS.md`) and never replace or reorder what is already in them. Read and link to documents in `design/` that the skill did not create, but do not edit them. When a file with one of the skill's names already exists in another format (for example an existing `DESIGN.md` that is a design system document), add a new section at its end and leave the rest as it is.
- Do not add private images or real user data to version control.

## 2. Set up the common ground

Read the project instructions and the `PRODUCT.md`, `TASTE.md`, `DESIGN.md`, `ANTI-PATTERNS.md`, `HISTORY.md` and `DIRECTIONS.md` documents under `design/`. Examine permitted local references if there are any; the user puts images in `design/references/liked/` and `design/references/disliked/`. Create the two `README.md` files there from the templates only when the user asks where references go or supplies one. Do not invent a missing preference. If the user rejected something explicitly, add the round, the scope and their own words to `HISTORY.md`. If the reason is unknown, write "not stated". Do not count a mere request for new options as a rejection.

Write the target task in one sentence. Set the same sample data, starting state, required actions, realistically long text and success condition. Preserve the product's current behavior, accessibility, data contracts and mandatory platform rules. Use fake data and reversible local interactions.

Describe the current screen and the rejected ones in one line each. What is seen at first glance? What does the user choose? Where does the result open? Also record the most predictable solution.

## 3. Three independent ideas before code

For each idea, start again from the common task. Do not give the others the first idea's component tree as a starting point. First find three different user questions, for example "What is next?", "What changed?", "What can I act on right now?". All of the questions must get the same main task done.

For each idea, take a single working principle from another field. You can take time order from a train timetable, or simultaneous review from an editing desk. These are examples; do not use the same three themes in every round. Turn the inspiration into a concrete interface decision. Remove decoration that adds nothing to the product.

**Difference test**: fill in the `REPORT.md` matrix with text first. Compare the pairs A/B, A/C and B/C, and each candidate with the rejected designs in the same scope. If a fundamental change was asked for, compare with the current screen too.

1. The main regions of the screen and their relation to each other
2. The information read first and the reading order after it
3. The basic unit the user works on
4. The way of navigating and switching context
5. The steps of the main action and where the result is shown
6. Information density and the way detail opens

The default threshold is at least four concrete differences for every pair. The first two dimensions must always change. Do not count the same change twice. Give no points for differences in font, color, corner or shadow. Regenerate a candidate that misses the threshold from a new user question. If product constraints fix a dimension, state the constraint and report honestly the difference reached in the dimensions that can change.

Then choose typography, spacing, colors and motion. Explain which information each decision makes more visible. Apply approved brand constraints.

The antialgorithm skill can optionally help with idea generation.

## 4. Build separate prototypes

Give each round a unique id. Keep the earlier files. Use the existing preview infrastructure or an isolated local workspace. On the web, separate stories or development-only routes are suitable; on desktop, separate previews or sample windows. Check that drafts do not end up in the release package or in automatic route discovery; when needed, use a temporary workspace outside the repository. Do not change production routes, shared styles, the database or real services.

You may share data and basic accessible controls. Build the main layouts independently. In every candidate, make the same task work from start to finish, the way back, and at least one empty or error state. Do not add decorative fake buttons. If the application cannot be run, prepare the local prototype that is possible and explain its limit.

When the work is delegated to another agent, note that three independent prototypes suit three separate delegated tasks, which also keeps one idea's component tree out of the others. Each task must carry the shared task definition, the shared data and the active review mode with its limits, because a delegated agent does not read this skill.

## 5. Evaluate in the selected mode

In manual mode, run the difference test on the code only and hand the review steps to the user. Leave visual evaluation and interaction tests to the user. The four items below apply only in headless or interactive mode, and only as far as permitted.

- For the web, try for example 1440×900 and 390×844; for desktop, the normal window and the narrowest supported one. Capture images from the same data with a tool that fits the platform. Save the files with the round and candidate name.
- Actually complete the main task. Check keyboard order, visible focus, long content, overflow, contrast and the way back. State what you could not test.
- In a separate evaluation pass, first look only at the images and the task. For each candidate, write the element that draws attention first, the biggest problem and one tradeoff. If there are no images, do not claim that you did a visual review.
- Fix the most important problem, repeat the affected test and run the difference test again on the final screens. If candidates have grown alike, replace the one that converged.

In every mode, copy the `REPORT.md` template in this folder to `design/rounds/<round-id>/REPORT.md` and fill it in. Add the round id, a short summary, the preview locations and a link to the report to `DIRECTIONS.md`. Give the user the images if there are any, how to open the previews, strengths and weaknesses, and your recommendation with reasons. Leave the choice to the user.

## 6. Apply the decision

Keep the production UI unchanged until the user picks a version and asks to apply it. When the user asks to apply, integrate the selected version with real data and existing components. Preserve business logic and accessibility. Run the checks the review mode permits. In manual mode, leave the final visual comparison to the user. Do not ship the preview code. Report the result and the remaining differences.

Add the decision to `HISTORY.md`. Write approved rules to `DESIGN.md`, and only explicitly stated lasting preferences to `TASTE.md`. Do not spread feedback on a single screen to the whole product. If the user changes their mind, link the new decision to the earlier record.
