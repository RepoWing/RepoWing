# Review an agent's patch from Android

A CSV export times out on large accounts. The agent says it switched to streaming and all tests pass. You have three changed files on your phone.

| File | Review question |
| --- | --- |
| `exportCsv.test.ts` | Would this fail if the old implementation returned? |
| `exportCsv.ts` | Can the first row reach the output while more rows are arriving? |
| `debug.log` | Does this file belong in the commit? |

## Start with the assertion

Open **Changes** in [RepoWing Mobile](https://repowing.com/products/mobile/). Check the project and branch. Open the test diff first.

A test that only checks the final CSV string could pass with either implementation. Select the line that checks the result and give the agent a case that separates the two.

> Supply the first row and hold back the second. Check that the writer receives the first row before releasing the second. Show me the result against the previous implementation.

Now inspect the production diff. Follow the path from the input to the writer. A loop that still builds one large string before writing it could reproduce the same delay.

## Make the Git selection explicit

Stage the implementation and test. Check that **Staged** lists those two files and that the scratch log remains outside the selection.

If nothing is staged, RepoWing offers to commit all changes. That can include new, unignored files and deletions. Check the button label before committing. If one file appears in both groups, read its staged version separately. Prepare a partial-file selection on the PC.

After committing, confirm the branch and the remaining working changes. Decide separately whether to push.

[Git review documentation](https://repowing.com/docs/changes-and-git/) · [Back to the guides](../README.md)
