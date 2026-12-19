# What to check before tapping Allow once

You asked Claude to fix a slow export. Your phone lights up with a request to run `npm test -- exportCsv`. Should you approve it?

Start with the task you gave the agent. A test makes sense here, but the command alone tells you little about what the project runs.

## Read the whole request

1. **Check the project and working folder.** A root package and a nested package can define different commands with the same name.
2. **Read through the end of the command.** Is there a second operation after the test? Would the action contact an external service or modify data?
3. **Check what the project actually runs.** Look at the test script and any setup or cleanup it invokes. A familiar command in an unfamiliar checkout still deserves a review.

If you cannot verify it from your phone, leave the request pending or deny it. When the agent accepts a reason, try this.

> Show me the test script and any setup it runs. I only want the export regression test. Wait for my decision before executing it.

## Know when you will get a prompt

[RepoWing Mobile](https://repowing.com/products/mobile/) shows requests the agent actually raises. Claude and Codex can ask for a decision depending on their mode. Claude Bypass and Codex Full access can act without asking. Cursor's SDK does not offer per-tool prompts.

Before leaving the PC, check which agent and mode you selected. For an investigation, consider Claude Plan or Codex Read only. A request in a prompt is not an access control.

## After the test

Check which tests ran, then open the changed test. Eight passing tests only help if one covers the original failure. For a large export, ask whether the test verifies that output starts before the final row arrives.

[Review the diff and staged files](mobile-review.md) · [Approval documentation](https://repowing.com/docs/tool-approvals/)
