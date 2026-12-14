---
name: verify-on-screen
description: Verify on the user surface before claiming done: reproduce the exact path the user will take, prove the outcome there, and report with evidence.
---

# Verify on the user surface before claiming done

## Reproduce the user path first

- Open the exact surface the user will use, such as the desktop shortcut, the phone entry point or the app section itself, rather than trusting a build report or a settings flag.

- Start from a realistic state, including an already open browser profile, saved preferences that can hide a section, and data imported from an earlier version.

- Check that every section, button and imported item the user asked to keep is visibly present, not merely stored somewhere behind a hidden toggle.

## Prove the outcome, not the mechanism

- Run one harmless end to end sample through the finished path, such as uploading a sample file and confirming the expected output appears, or opening a synced folder on the target device and confirming the notes are inside it.

- Compare counts and names on both sides of any copy or migration before reporting success, and name anything that did not arrive.

- Treat the user's screen as the source of truth when it disagrees with a build log, and repair from what they see instead of arguing from the log.

## State limits early and once

- Say plainly, before building, when a platform limit blocks part of the request, such as a hosted app being unable to hide the shell around it or set its own external icon.

- Offer the working route around the limit in the same message, and do not repeat the same limit explanation across later attempts without new information.

- Never present a partial workaround as the full result the user asked for, and label what is still untested when you cannot reach their exact device.

## Report with evidence

- Report what you opened, what you saw there and what sample you ran, in a short count the user can check in seconds.

- Ask the user to test only after your own check passes, and ask for the one specific thing their screen can confirm that yours cannot.

## Alternatives for better results

- Keep the previous working version reachable until the new one is verified on the user surface, so a failed redesign never strands the user without their data.

- When a fix needs several attempts, change one variable per attempt and retest the same user path each time, so the attempt that works is identifiable.
