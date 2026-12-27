# Review mode

Determine the mode in every round, for every fix and before applying to the product. This rule also applies to previews, tests, screenshots, automatic retries and helper tools.

1. Apply the user's explicit constraints of the moment. "Open no window" turns off visible automation in every case. "I will look myself" means manual.
2. Use the mode given explicitly for this request, for example "Check headless this time". This preference does not carry over to the next request. On conflict or ambiguity, choose manual. "Test it" or "apply it" alone does not permit a visible window or a headless UI run.
3. Without a temporary choice, read the single valid `review_mode` line in the project's `design/REVIEW.md`. If it is missing or broken, use manual. A stored `headless` or `interactive` mode counts as a standing request for that project, and the user's constraints in the current message still override it. Edit the permanent setting only when the user explicitly wants to change the project default. State the active mode in the result.
4. If a higher-priority instruction demands a visible test and the active mode does not allow that test, do not start it; report the conflict.

## Examples

- No setting and a request to design: manual.
- Project manual, "headless this round", and the app needs a visible window: manual, no window.
- Project manual, "interactive this round": visible testing is permitted for this round only. The next round is manual.
- Project interactive, "I will look myself": manual.
- Project manual, "apply B": integrate the code and open no UI.

## manual (default)

- Prepare the prototypes and the needed code. Review the source code, the differences and the design matrix. Check the commands and chained scripts. Run only static checks that are known to open no window. If you are not sure, do not run it.
- Do not start an application, browser, simulator, dev server, UI test, screen recording, screenshot tool or headless session. Do not attach to the user's open session. Do not touch focus, cursor or keyboard.
- Give the user the exact commands to run locally, the A/B/C paths or window choices and how to stop. Write them from project information, without running them. Mark guesses.
- The visual status is "Waiting for human review". Do not count a flow you did not run as passed. If the user provides screenshots, you may evaluate only the shared material. Asking the user for screenshots is not required.

## headless: invisible verification only

Use an isolated temporary session. Before running, check the tool, its configuration, startup hooks, failure behavior and report opening options. Run automated UI checks if you can verify that no browser, application, debugger or report window will open. Do not attach to the user's existing session. If support is missing or uncertain, or a test fails, do not switch to visible mode. Keep the errors and leave the remaining checks to manual review. Stop only the processes you started.

## interactive: visible verification

This mode can open windows on screen and change focus. Use it only when explicitly selected, in an isolated test session limited to the scope. Before starting, say that a visible window will open. Do not manage the user's existing tabs or running applications. Close only your own test processes.

## Common handover

Automated checks do not mean the product design is accepted. Wait for the user's choice. A mode change alone does not start a test. Give three short questions for the manual check:

- Which information stands out at first glance?
- In which option can you complete the same task and return more comfortably?
- In a narrow window, which information disappears or which action gets harder?
