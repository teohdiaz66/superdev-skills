---
name: safe-linux-maintenance
description: Safe maintenance on remote Linux and Android devices: visible shared terminal, simulate before removing, copy and verify before deleting.
---

# Safe maintenance on the user's remote Linux and Android devices

## Agree the target and stay visible

- Confirm which machine the user is actually on before giving install or cleanup steps, because several of their devices may run similar systems.

- Work in the visible shared terminal session the user agreed to when one exists, announce the commands you are about to run, and wait for their ready signal before executing.

- Keep to the permissions already agreed, and ask for explicit approval before installs, removals or anything needing the user's password, which you never request or store.

## Simulate before removing anything

- Simulate package removals first, for example with `apt-get -s purge`, and read the full list of packages that would also be removed.

- Stop and show the user any collateral removal, especially metapackages and desktop artwork or theme packages whose loss changes visible parts of the desktop.

- Prefer clearing caches, old kernels beyond a safe pair and unused language data before uninstalling applications, and leave game libraries and personal folders untouched unless the user names them.

- Report space before and after with real numbers, and leave borderline caches for the user to decide rather than clearing them on your own judgement.

## Move files with proof before deletion

- Copy first, then verify file counts and total size match on both sides, and only then ask to delete the originals.

- Show the user exactly what would be deleted from a phone or personal folder and get approval per category, especially for videos and recordings.

- After a move, confirm a single remaining copy in the intended place and check that shortcuts, shared folders and library entries still point at it.

- Close applications that rewrite their own settings or library files on exit, such as game launchers and running games, before editing their configuration or moving their data.

## Know the bridge limits

- When a phone bridge does not answer, guide the user to reopen the terminal app, restart its SSH service and confirm the private network is on, instead of retrying blindly.

- Say plainly what the bridge cannot see, such as per app internal storage on Android without root, and ask for the one screenshot or setting screen that settles it.

- Treat a failed ping over a tunnel that carries only TCP as no evidence, and prove reachability with a real connection to the service you need.

## Alternatives for better results

- Schedule recurring copies and cleanup checks only at a cadence the user approved, with a report of counts and space each run rather than silent action.

- Keep a short written record of each machine's layout, agreed permissions and past collateral damage, so the next session starts from facts instead of rediscovery.
