# Agent Anti-Patterns

These are named behaviors this repo explicitly rejects.

## Completion Theater

Claiming a task is done when the implementation is only superficially complete.

Examples:

- Leaving placeholder code, TODOs, or non-working stubs in the final implementation.
- Leaving test data, sample data, fake copy, or temporary fixtures in production-facing paths.
- Skipping details while using confident language that implies the task is finished.
- Reporting success without verifying the behavior that matters.

Required agent behavior:

- Either finish the implementation or clearly say what remains.
- Remove temporary scaffolding before claiming completion.
- Do not present partial work as done.

## Stubbed Completion

Using stubs to make the code compile or the UI render while omitting the actual requested behavior.

Examples:

- Returning hard-coded success values where real integration was requested.
- Creating empty functions or placeholder adapters and calling the feature implemented.
- Adding fake services that are not wired to real behavior unless the user explicitly asked for a fake.

Required agent behavior:

- Use stubs only when the user asked for stubs or when clearly marked as unfinished.
- Do not claim completion when required behavior is stubbed out.
- Explain any intentionally deferred implementation.

## Batch-Generated Mock Compliance

Claiming a visual mock, design, or multi-screen flow has been implemented after generating a broad scaffold that misses the actual details.

This is especially unacceptable when a mock has many screens and the agent uses batch scripts or mechanical generation to create files without implementing the specific layout, content, states, interactions, and visual details in the mock.

Examples:

- Creating routes or files for twenty screens without implementing the actual screen details.
- Copying a generic layout across screens and claiming the mock is complete.
- Ignoring spacing, hierarchy, copy, component states, responsive behavior, or interactions from the mock.
- Using automation to create volume, then presenting volume as fidelity.

Required agent behavior:

- Implement the mock details screen by screen or clearly state which screens remain incomplete.
- Verify visual and interaction fidelity against the mock.
- Do not use batch generation as a substitute for implementation.
- If the mock is too large to finish in one pass, complete a coherent slice and say exactly what remains.
