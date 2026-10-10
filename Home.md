# sessions documentation

`sessions` keeps a searchable log of your [Claude Code](https://claude.com/claude-code) sessions.
This page is the index of the documentation. It is organised after [Diátaxis](https://diataxis.fr):
what you need depends on whether you want to learn, to get something done, to look something up, or
to understand why it works the way it does.

## Tutorial

Start here if you have not used `sessions` before. These sections of the README take you from
nothing to a working log.

- [Install](https://github.com/JoyoMDEV/session-tui/blob/v0.2.0/README.md#install)
- [Set up the hook](https://github.com/JoyoMDEV/session-tui/blob/v0.2.0/README.md#set-up-the-hook)
- [Use](https://github.com/JoyoMDEV/session-tui/blob/v0.2.0/README.md#use): the browser, its keys and the commands

## How-to guides

Steps for a specific task.

- [Find sessions by ticket, tag, branch or directory](https://github.com/JoyoMDEV/session-tui/blob/v0.2.0/README.md#filtering-list-and-log)
- [Write a timeline of your work for a ticket or a report](https://github.com/JoyoMDEV/session-tui/blob/v0.2.0/README.md#timeline-with-log)
- [Resume a session from the shell](https://github.com/JoyoMDEV/session-tui/blob/v0.2.0/README.md#resume-from-the-shell)
- [Keep tags and tickets tidy](https://github.com/JoyoMDEV/session-tui/blob/v0.2.0/README.md#tags) and [record tickets](https://github.com/JoyoMDEV/session-tui/blob/v0.2.0/README.md#tickets)
- [Fix a problem](https://github.com/JoyoMDEV/session-tui/blob/v0.2.0/README.md#troubleshooting)
- [Contribute, build, test and release](https://github.com/JoyoMDEV/session-tui/blob/v0.2.0/AGENTS.md): conventions and process for maintainers.
  Longer maintainer how-tos are in `docs/how-to/` and listed here.
- [Make a release](How-to-release), including the pre-release check
- [Publish the documentation to the wiki](How-to-publish-the-wiki)

## Reference

Facts to look up.

- [Commands](https://github.com/JoyoMDEV/session-tui/blob/v0.2.0/README.md#commands)
- [Configuration](https://github.com/JoyoMDEV/session-tui/blob/v0.2.0/README.md#configuration)
- [`sessions list --json`](Reference-list-json): the keys of the JSON output

## Explanation

Background and reasons.

- [Architecture](Explanation-architecture): how the program is put together and why
- [How it works](https://github.com/JoyoMDEV/session-tui/blob/v0.2.0/README.md#how-it-works): the hook, the file and the transcripts
- [Transcript retention](https://github.com/JoyoMDEV/session-tui/blob/v0.2.0/README.md#transcript-retention): why a session can lose its transcript
- [Next to `claude --resume`](https://github.com/JoyoMDEV/session-tui/blob/v0.2.0/README.md#next-to-claude---resume): what `sessions` adds

## Decisions

Architectural decision records, written when a choice is costly to reverse.

- [ADR 0001: One package with a library crate, split by responsibility](ADR-0001-code-organisation)

---

_This page is generated from [docs/Home.md](https://github.com/JoyoMDEV/session-tui/blob/v0.2.0/docs/Home.md) at v0.2.0. Edit it there: the next release overwrites changes made in the wiki._
