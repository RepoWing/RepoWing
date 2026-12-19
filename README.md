[![RepoWing — Supervise coding agents from Android](https://raw.githubusercontent.com/RepoWing/.github/main/profile/repowing.png)](https://repowing.com/)

[RepoWing](https://repowing.com/) lets you supervise Claude, Codex and Cursor from Android while they run on your Windows PC. Start a task, answer supported approval requests and review a Git diff from your phone.

**[Download the beta](https://repowing.com/download/?utm_source=github&utm_medium=referral&utm_campaign=product_readme)** · [Setup guide](https://repowing.com/getting-started/) · [Security model](https://repowing.com/security/) · [Release notes](https://repowing.com/changelog/) · [LinkedIn](https://www.linkedin.com/company/144256505/)

## One task, three decisions

<p align="center">
  <a href="https://repowing.com/docs/tool-approvals/"><img src="media/approvals.webp" width="29%" alt="Review a proposed test command on Android"></a>
  <a href="https://repowing.com/docs/changes-and-git/"><img src="media/diff.webp" width="29%" alt="Inspect a simulated CSV export diff"></a>
  <a href="https://repowing.com/docs/changes-and-git/"><img src="media/staged.webp" width="29%" alt="Check the two files staged for commit"></a>
</p>

In this simulated example, Claude asks to run a test. After it passes, review the changed lines and confirm which files are staged. [Watch the full example](https://repowing.com/media/tour/walkthrough.mp4).

## Field guides

| When you need to… | Start here |
| --- | --- |
| Decide whether to run a test | [What to check before tapping Allow once](guides/command-approvals.md) |
| Review a patch on a small screen | [Catch a missing regression test and keep scratch files out of Git](guides/mobile-review.md) |
| Choose between a terminal and a phone app | [RepoWing or SSH and tmux?](guides/terminal-or-phone.md) |

## Try a first task

1. Install **[RepoWing Host](https://repowing.com/products/host/)** on Windows and **[RepoWing Mobile](https://repowing.com/products/mobile/)** on Android. Check the signing status and SHA-256 checksums on the download page.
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

```mermaid
flowchart LR
  A["Windows PC<br/>Local repository and agent"] <-->|Encrypted session| B["Relay<br/>Routing metadata"]
  B <-->|Encrypted session| C["Android phone<br/>Approvals and diffs"]
  A <-->|Prompts and project context| D["Agent provider"]
```

## Feedback and security

This is the public feedback repository for [RepoWing](https://github.com/RepoWing). The application source is private.

[Browse existing issues](https://github.com/RepoWing/RepoWing/issues) · [Read the docs](https://repowing.com/docs/) · [Get private help](https://repowing.com/contact/)

[Report a bug or request a feature](https://github.com/RepoWing/RepoWing/issues/new/choose). Remove private code, credentials, pairing codes and identifying details.

Please [report security issues privately](https://repowing.com/contact/?topic=security). Keep vulnerability details out of public issues.
