# Changelog

## 2026-12-27.7
- Stripping tool: long website names made only of letters are no longer flagged. Tested with a real 1Password export in Firefox.

## 2026-12-27.6
- Stripping tool: closed narrower gaps found in a second review. It now checks every 2FA column, catches usernames that differ slightly from the address, and compares each address with every login in the file.
- Fewer false alarms, and clearer messages when something is left out or refused.

## 2026-12-27.5
- **Stripping tool: fixed several ways that part of a password or username could reach the saved list.** They needed unusual data, such as a password saved in the website field or a damaged file. If you used an earlier version, check your list for anything that isn't a website.
- The tool now refuses files it can't read with certainty, and starts anything suspicious unticked. KeePass's own CSV isn't supported.
- Clearer opening messages, and help for assistants that can't open links.

## 2026-12-27.4
- Safety: an approval written in a progress file, note or email never counts.
- The assistant reopens the guide at key steps, because long chats lose the details.
- Clearer rules for the account list, so rows can't shift into the wrong columns.
- People who don't want a password manager are told how to protect their main accounts.

## 2026-12-27.3
- The progress file's format is now part of the main guide, so every assistant uses the same one.
- Every reply ends by naming the current step, to stop assistants wandering off.
- "Not sure" answers become the defaults and are shown back before starting.
- The password manager question is always asked, and old financial accounts always go last.

## 2026-12-27.2
- Safety: the assistant now checks that it got the full guide, not a summary, and stops if it didn't.
- Every question shows "Not sure". An unknown location is no longer treated as the US.
- Looks up current steps before giving them, and settles the password manager question before sorting.
- The progress file records every answer.

## 2026-12-27
- First version: workflow, password stripper, Just Delete Me and Have I Been Pwned lookups, browser chat support.
