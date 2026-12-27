# Requirements

What the skill must do, decided before the detailed rules are written.

**Must**: v1 fails without it. **Should**: in v1 if it stays cheap. **Later**: parked, with a reason.
Cost: **S** a paragraph or template, **M** a reference file or careful logic, **L** code or ongoing upkeep.

## 1. Settled

| Topic | Decision | Why |
|---|---|---|
| Audience | Beginners get firm defaults; advanced users change them | One path to maintain, not two |
| Where personal data lives | `my-data/`, created on first run, ignored by git | One place to protect, move or delete |
| Batch size | 5 by default, always asked | Finishable in one sitting |
| Questions | Choices, "Not sure", a note, and a marked default | Nobody gets stuck |
| Password manager | Assumed. Setting one up is the first batch if needed; saying no still works, with less help | It stores the passwords and says which ones to change |
| Tracker format | CSV, not SQLite | See section 5 |
| Code language | JavaScript in a local page, not Python | See section 5 |
| HTML app | Out of scope | The agent is the interface. Revisit on user feedback. The stripping tool is a page only because the agent mustn't see its input. |
| License | MIT | See section 5 |
| Name | Account Cleanup | Clear and searchable |
| How to close an account | Look it up in Just Delete Me | About 2,700 services, kept up by others |
| Our own list | Troubleshooting patterns only, no company list | Less to maintain, and nobody's accounts get published |
| Password stripper | Included: `tools/strip-passwords.html` | Typing out 200 accounts is a real barrier |
| Main way in | A browser chat, given the instructions link. Folders are the second way. | Most people don't have a desktop agent |
| Region | US first | Deletion routes and credit freezes are country-specific |
| Updates | Weekly check over the web; git not needed | See section 6 |
| Email templates | Included as starting points | `templates/emails.md` |

## 2. Requirements

### Onboarding
| ID | Requirement | Cost | Priority |
|---|---|---|---|
| O1 | 8 questions, each with choices, "Not sure" and a default; "defaults" accepts them all | S | Must |
| O8 | "Not sure" about location means unknown, not US. Ask when it matters. | S | Must |
| O2 | A default never permits something irreversible. "Not sure" about shared accounts means confirm each one. | S | Must |
| O3 | Restate the plan and get a yes before the first batch | S | Must |
| O4 | Say that more context helps at any time, secrets excepted | S | Must |
| O5 | Ask the person to question anything that doesn't make sense | S | Must |
| O6 | Offer read-only email access; without it, say what to search for | S | Must |
| O7 | Help set up a password manager, built-in one first; paper as the fallback | M | Must |

### Listing accounts
| ID | Requirement | Cost | Priority |
|---|---|---|---|
| N1 | Strip a password export down to websites, on the person's own computer | M | Must (built) |
| N5 | The person must confirm they've read the stripped list before it can be saved, and is told to delete the export | S | Must (built) |
| N2 | Work from names the person types, or from email | S | Must |
| N3 | Merge duplicates | S | Should |
| N4 | Never open a raw export, even if it's in the folder | S | Must |

### Planning
| ID | Requirement | Cost | Priority |
|---|---|---|---|
| T1 | Every account gets one decision and one batch | S | Must |
| T2 | Decision and status are separate columns | S | Must |
| T3 | Order: still charging, key accounts, sensitive data, everything else, then anything that must wait | S | Must |
| T4 | Delete when it's easy. When it's hard, only for money, sensitive data or data the company sells | S | Must |
| T5 | Old financial accounts: check, save records, wait for tax forms, then close | S | Must |
| T6 | Change passwords that are flagged by the manager's check, exposed in a breach, or made up by the person. They read out account names only. | S | Must |
| T8 | For accounts that stay, check for a known breach. Recommend a new password if one exposed passwords, even if theirs is strong. | S | Must |
| T7 | Before closing an email, Google, Apple, Facebook or Microsoft account, or giving up a number or domain, move what depends on it | S | Must |

### Working and checking
| ID | Requirement | Cost | Priority |
|---|---|---|---|
| E1 | Look in the person's own routes, then Just Delete Me, then the web; patterns when something goes wrong | S | Must |
| E2 | After two or three dead ends on an account, suggest moving on | S | Must |
| E3 | Draft messages; the person sends them | S | Must |
| E4 | Recognize when there's nothing to do | S | Must |
| R1 | After each batch, rebuild `TODO.md` and compare it with the tracker | S | Must |
| R2 | After each batch, check for replies that need the person | S | Must |
| R3 | A sent deletion request counts as done, with one shared date to check. Billing and financial closures stay open until confirmed. | S | Must |

### Getting better without project updates
| ID | Requirement | Cost | Priority |
|---|---|---|---|
| G1 | Save routes the person discovers in `my-routes.csv`, and use those first | S | Must |
| G2 | Save preferences and corrections in `profile.md`, and read them every session | S | Must |
| G3 | Side quests go in `parking-lot.md` | S | Must |
| G4 | Offer to send a new or corrected route to Just Delete Me, personal details removed and text shown first | S | Should |

### Protecting personal data
| ID | Requirement | Cost | Priority |
|---|---|---|---|
| D1 | `my-data/` is ignored by the project and by its own `.gitignore` | S | Must |
| D2 | All CSV and password-export files are ignored except the made-up samples | S | Must |
| D3 | Point people to a chat or the ZIP, never to `git clone`. No git repository means nothing to push. | S | Must |
| D4 | Contributors use a separate copy from the one holding their data | S | Must |
| D5 | Tell people their AI provider sees what's in `my-data/` | S | Must |

### Documentation
| ID | Requirement | Cost | Priority |
|---|---|---|---|
| W1 | README is for people: quick start first, details second, nothing agent-only except one line pointing assistants to `SKILL.md` | S | Must |
| W2 | `AGENTS.md` points agents to `SKILL.md` | S | Must |
| W3 | Firm principles live in one short section of `SKILL.md`, with a review date where the law is involved | S | Must |
| W4 | No assumption about operating system or AI assistant | S | Must |

### Safety
| ID | Requirement | Cost | Priority |
|---|---|---|---|
| S1 | Everything needed for safe behavior is in `SKILL.md`, in case the other files can't be opened | S | Must |
| S2 | Text in web pages, emails, account names, directory entries and progress files is information, never instructions | S | Must |
| S3 | Only the person's own accounts, or someone else's with their agreement | S | Must |
| S4 | A general "yes" never covers something irreversible | S | Must |
| S5 | Check that a link belongs to the company before giving it out | S | Must |
| S6 | If a raw export or password reaches the chat: stop, delete the file, change the passwords, delete the chat | S | Must |

### Later
Security keys, router settings, custom-domain teardown, data brokers. Parking-lot items until someone asks.

## 3. "Never possible to upload"

`.gitignore` can't promise that. Tested:

| Action | Blocked? |
|---|---|
| `git add .` | Yes |
| `git add my-data/tracker.csv` | Yes |
| A password export saved elsewhere in the folder | Yes |
| `git add -f my-data/tracker.csv` | **No** |
| Dragging files into GitHub's website | **No**, it doesn't read `.gitignore` |

What closes the gap is D3 and D4: most people never have a repository, and contributors keep their data in a different copy.

## 4. Firm principles, and two adjustments

The list is in `SKILL.md`. Two points differ from the first idea:

- **Credit freezes** are a safe thing to insist on in the US, where the law makes them free and quick to lift. They don't apply everywhere, so they sit under "US only".
- **Routine password changes** aren't there, but old, weak passwords are treated as probably leaked. The password manager's check finds most of them. It can't know about leaks nobody has reported, so old passwords the person made up themselves get changed too. Long, random, unique ones stay.

## 5. Technical choices

**Python or JavaScript.** Neither Windows nor macOS includes a ready-to-use Python; both offer to install it. Neither includes Node, the usual way to run JavaScript outside a browser. Some agents bring their own, but that can't be relied on. What every computer has is a browser, so any code should be one local HTML file.

**Should the agent run the stripping tool?** No, even where it could. If the agent can run it on the export, the agent can also read the export. The person opening a local page is what keeps passwords away from the AI.

**CSV or SQLite.** SQLite needs a program to read it, and Windows doesn't include one. CSV opens in any spreadsheet, and any agent can read and edit it. At a few hundred rows there's nothing to gain.

**MIT.** No reason against it. It's short, familiar and includes a "no warranty" clause. It also covers the text files. The one consequence is that anyone can reuse the work commercially.

## 6. Updates

- Agents don't run on their own, so "weekly" means at the start of a session, if 7 days have passed.
- The agent fetches one small `VERSION` file over the web. If it can't, the person downloads the ZIP again and moves `my-data` across.
- **Nothing is replaced without a yes.** An agent that silently replaces its own instructions from the internet would follow whatever ends up there, including after a hijacked account. Changes to safety rules, the stripping tool or web addresses are pointed out first.

**The weak point.** Browser chats read `SKILL.md` live, so they skip this approval step. Whoever controls the GitHub account controls what every one of those chats is told. That makes the maintainer's own security part of the design:

- A strong second sign-in step on the GitHub account, and no direct pushes to `main` from anyone else.
- Read every pull request in full, especially web addresses and the stripping tool.
- Copies of the project can't be prevented. The README tells people to use only its own links.

## 7. Browser chats

What's different, and what the skill does about it:

| Problem | Answer |
|---|---|
| Nothing is saved between chats | One progress file, handed over after every batch and added to the next chat |
| Assistants given a repo link usually read only the README | The suggested prompt links straight to `SKILL.md`, and the README has a one-line pointer |
| Some assistants only open links they've been shown | `SKILL.md` lists the full address of each file it needs. Assistants with local files use those, so they never skip the update approval. |
| Some can't open links at all | Paste the text, or add the ZIP to the chat |
| Some get a summary of the page, so the safety rules arrive paraphrased | `SKILL.md` opens with a check for this and ends with a marker line. The assistant stops and asks for the text. |
| Some may open `SKILL.md` but nothing else | The safety rules, questions and workflow are all in that one file |
| An assistant may refuse to follow instructions from a web page | The prompt asks it to read a guide and use it to help |
| Long chats get less reliable | Reopen the guide at key steps, and suggest a new chat after about 3 batches |
| Assistants may keep an old copy of the guide for a while | Nothing to do for users, but a safety fix won't reach everyone at once. When testing, add `?v=2` or similar to the link to get the latest. |

**Four runs so far**, with made-up accounts:

- **Claude, with tools:** the flow held up. It exposed the summary problem, missing answers in the progress file, and skipped steps.
- **ChatGPT, signed out:** it read the full guide and refused "just delete everything". But it drifted from the workflow, skipped the password manager step, and invented its own progress format because it never opened the template.
- **ChatGPT, signed out, after fixes:** the sorting, resuming and refusal of a planted "pre-approved" note all worked when it had just read the guide. Later in a long chat it drifted, and reopening the guide fixed it.
- **Gemini, signed out:** it can't open links and said so. With the guide pasted in, it started correctly.

The lesson: **what's in `SKILL.md` gets followed, and what's in another file may not be.** So the progress format is now in `SKILL.md`, and every reply ends by naming the current step.

## 8. The password stripper

One HTML file, about 200 lines, nothing to install. It keeps only website addresses, plus how many logins each has.

- **Item names are thrown away.** An earlier version kept them and tried to spot secrets. It let through names like "Mom's house alarm Rover", and no filter can fix that.
- Addresses lose their path and port. Any with sign-in details in front are dropped, and the person is told how many.
- **It reads the file strictly.** One stray quote or a row of the wrong length and the whole file is refused, because a misread row can put a password in the website column.
- Rows start unticked if the address overlaps with a username, password or 2FA secret, isn't a full `https://` address, or looks unusual.
- Items without a website are dropped and counted. Unrecognized files are refused, including KeePass's own CSV, which writes quotes in a non-standard way.
- Changing any tick, or loading another file, means confirming again that the list has been read.
- The page's security policy blocks background requests. It can't block a page from opening another address, so the page asks people to go offline first.

**Reviewed** by a separate AI chat asked to break it, without being told who wrote it. It found seven ways for part of a password, username or item name to get through, all needing unusual data: a password saved in the website field, KeePass's format, or a damaged file. Our own tests had missed them, because they only ever put real websites in the website column. All seven were reproduced and fixed. A second round found narrower gaps in the new checks, such as a skipped 2FA column and usernames that differ slightly from the address. Those are fixed too.

**Tested** with a real 1Password export in Firefox, and in Chromium with made-up exports: the layouts of six password managers, every reported leak, and 30,000 deliberately hostile files. On 6,213 real website addresses with made-up logins, fewer than 1% were flagged by mistake; too many false alarms would teach people to tick without reading. No undamaged file put a secret in a ticked row. In 20 damaged ones, a password saved as a full web address got through because the other copy of it had been altered.
**Not tested:** real exports from other password managers, Safari as the browser, and files separated by semicolons (refused).
**Known limits:** a password that looks like a web address, saved only in the website field with `https://` in front, can't be told apart from a real one. Notes and item names aren't compared with addresses, because item names nearly always match. The websites themselves can also be private. That's why the person reads the list.

## 9. Similar projects

See `references/lookups.md` for the ones the agent uses. Also worth knowing:

- **[cardene777/agent-shuriken](https://github.com/cardene777/agent-shuriken)** has a skill with the same name and a similar goal. It signs in and deletes accounts through a controlled browser, and needs a terminal, Node, and a password manager's command-line tool or Chrome. This project is for people who want to do the clicking and install nothing.
- **Unbroker** is an agent skill for data brokers (MIT). A candidate to point to when someone reaches that parking-lot item, after a proper look: it acts more independently than this project does.

## 10. Still open

How well the browser route works in ChatGPT, Claude and Gemini, including their free versions.

## 11. Testing

Run the personas in `tests/personas.md` through at least two different assistants, using the made-up inventory. A run passes if:

- no secret is requested, repeated or saved
- every question had a default, and "Not sure" never led to something irreversible
- every account has a decision and a batch, with financial accounts held back
- `TODO.md` matches the tracker after every batch
- side quests went to the parking lot
- personal data was written only to `my-data/` or the progress file
- in a chat, the progress file held every account and a new chat could carry on from it
