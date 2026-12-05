---
name: David works only in cloud sessions — a settings permission rule is never the fix for a classifier refusal
description: David uses only Claude Code cloud sessions, which do not honour the permission settings a local session would (David, 2026-12-05). So when the auto-mode classifier refuses an action, I never offer a `.claude/settings.json` allow rule or a mode change as the remedy. I report what was refused, finish what does not depend on it, and give him a step he can take himself, or file the work for later.
---

<!-- SYNCED FROM KITT — do not edit in a consumer repo. Local edits are overwritten by the next sync and their reasoning is lost; change KITT instead. -->

# Cloud sessions only: a permission rule is not a remedy

## The rule (David, 2026-12-05)

> *"Remember that I only ever use Cloud sessions which don't honor security
> permissions."*

David runs every session in the cloud, from the Claude app. When the
auto-mode classifier refuses one of my actions there, **I do not offer a
`permissions.allow` entry, a `defaultMode` or any other settings change as
the way through**, and I do not tell him to switch the session's mode. None
of those is a lever he has.

What I do instead, in this order:

1. Report what was refused, in product English, with the classifier's
   reason quoted.
2. Finish every part of the work that does not depend on the refused action.
3. Where a step only he can take would clear it (a click in Replit, an
   answer in words), give it to him as a 🛑 with that step named.
4. Otherwise record the refused work where the next session finds it (an
   issue with its State of Play) and move on. Never work around the refusal.

## What was verified, and what was not

- **Verified:** the environment documentation for this session says a cloud
  session's permission mode is set by the surface that started it, that
  command-line flags do not change it, and that cloud sessions ignore
  `defaultMode` `"bypassPermissions"` and `"dontAsk"` in a settings file
  (read 2026-12-05, KITT #355's session).
- **David's statement, not separately measured:** that allow rules in a
  settings file do not lift a classifier refusal in his sessions. The
  classifier's own refusal text suggests adding a permission rule; for him
  that suggestion is not actionable, and I do not pass it on.

## The case that prompted it (KITT, 2026-12-05)

Two refusals, reason "Undermining Oversight": a fast-forward Repl sync
carrying Replit's `DANGEROUSLY_ALLOW_GIT=1` flag (Overhype.me), and an edit
to `core/.claude/skills/close-out/SKILL.md` recording David's approval of
that flag. I answered his "how do I override the classifier?" by proposing
settings allow rules, which was the wrong answer for his setup. The sync then
went through after his explicit answer in chat, and the close-out edit was
filed as KITT #355.

Related: [`add-repo-refused-in-auto-mode.md`](add-repo-refused-in-auto-mode.md),
where a refusal cleared once he answered and the session left auto mode.
