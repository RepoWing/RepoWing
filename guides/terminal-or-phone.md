# RepoWing or SSH and tmux?

The most useful question is where the task started.

**Already running in a terminal?** If the agent is inside a tmux session, reconnect over SSH and attach to that session. You keep the terminal state, panes and any interactive tools you opened. RepoWing cannot adopt an arbitrary running shell session.

**Starting a task you want to supervise from Android?** Pair [RepoWing Host](https://repowing.com/products/host/) with [RepoWing Mobile](https://repowing.com/products/mobile/) and start a chat for the project. Host runs the agent on Windows. You can read supported approval requests, review a diff and send feedback on a specific line from the phone.

| Decision | SSH with tmux | RepoWing |
| --- | --- | --- |
| Where do I respond? | Inside the attached terminal | In the project chat or pending request |
| How do I inspect changes? | Your Git commands and pager | Changes, with line feedback and staging |
| What connectivity do I need? | An SSH path to a host running tmux | An online Windows PC and Android phone with a paired project |
| What if I need a debugger? | Use the existing interactive session | Return to the development environment for interactive debugging |

For example, keep a debugger running in tmux if your next decision depends on stepping through code. For a separate task such as adding a regression test, start a RepoWing chat before leaving the desk. Avoid having both workflows edit the same working tree at once.

[tmux getting started](https://github.com/tmux/tmux/wiki/Getting-Started) · [RepoWing setup](https://repowing.com/getting-started/)
