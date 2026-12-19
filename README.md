# RepoWing

[RepoWing](https://repowing.com/) lets you supervise Claude, Codex and Cursor from Android while they run on your Windows PC. Start a task, answer supported approval requests and review a Git diff from your phone.

[Download the beta](https://repowing.com/download/) · [Setup guide](https://repowing.com/getting-started/) · [Security model](https://repowing.com/security/) · [Release notes](https://repowing.com/changelog/)

## Field guides

| When you need to… | Start here |
| --- | --- |
| Decide whether to run a test | [What to check before tapping Allow once](guides/command-approvals.md) |
| Review a patch on a small screen | [Catch a missing regression test and keep scratch files out of Git](guides/mobile-review.md) |
| Choose between a terminal and a phone app | [RepoWing or SSH and tmux?](guides/terminal-or-phone.md) |

## Try a first task

1. Install **RepoWing Host** on Windows and **RepoWing Mobile** on Android. Check the signing status and SHA-256 checksums on the download page.
2. Connect an agent in Host, select a local project and choose **Add a phone**. Scan the QR code from Mobile and verify the matching code, project and agents before accepting on the PC.
3. Start a chat from your phone. Try asking “Which test covers CSV export? Show me the file and explain the assertion. Leave the files unchanged.”
4. Open **Changes** to inspect any edits before you stage or commit them.

Keep your PC awake and online with Host running. Your phone can use a different network.

| Agent | Provider access | Tool approvals |
| --- | --- | --- |
| [Claude](https://repowing.com/docs/claude/) | Anthropic API key | Depends on the selected mode |
| [Codex](https://repowing.com/docs/codex/) | Provider sign-in or API key | Depends on the selected mode |
| [Cursor](https://repowing.com/docs/cursor/) | Provider sign-in or API key | No per-tool prompts through the Cursor SDK |

## What travels between devices?

Your repository stays on your PC. After pairing, your phone and PC encrypt session content end to end, including the diffs you open. The relay sees routing information such as device connections and timing. Your agent may share project context with its provider under your account settings.

[Watch the example walkthrough](https://repowing.com/media/tour/walkthrough.mp4)

## Feedback and security

This is the public feedback repository for RepoWing. The application source is private.

[Report a bug or request a feature](https://github.com/RepoWing/RepoWing/issues/new/choose). Remove private code, credentials, pairing codes and identifying details.

Please [report security issues privately](https://repowing.com/contact/?topic=security). Keep vulnerability details out of public issues.
