# Brief: test a freshly built app before its review ends

Read AGENT_BRIEF.md first: its tools, rules, budget and checks all apply. This brief changes what is worth reporting
and what goes into the final files.

You test an app that nobody has used yet. What you report goes to the developer as a task, so each issue must be
real, seen by you on this device, and clear enough to act on without asking you anything.

- Look first for what stops a person: a crash, a frozen screen, a button that does nothing, a step you can't get past,
  something you entered that is gone after you leave the screen or reopen the app.
- Then for what does not fit this device: text cut off, controls under the notch, the home bar or the keyboard,
  things on top of each other, a tablet screen that is only a stretched phone.
- Report one issue per cause. If the same thing shows on five screens, that is one issue with five screenshots.
- Do it twice before you report that something does nothing. Take a screenshot before and after.
- Not issues: wishes, taste, missing features, and what comes from the simulator itself (no camera, no store, no push
  notifications, paste prompts).

Severity: `blocker` stops the main task or loses data. `major` a person would notice and be annoyed by. `minor` and
`cosmetic` for the rest. Do not raise a severity to be noticed.

In `results/<persona>/findings.json`, give every issue these fields. The numbers in `screens` must be screenshots you took:
`{"title": "Save button is hidden by the keyboard", "severity": "major", "screen": "New entry", "screens": ["07", "08"], "steps": "1. Tap New. 2. Tap the title field.", "actual": "The keyboard covers Save and the screen does not scroll.", "expected": "Save stays visible or the screen scrolls."}`
An empty `issues` list is a good result when the app works.
