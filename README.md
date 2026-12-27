# Account Cleanup

**Clean up your old online accounts with help from the AI assistant you already use.**

## Quick start

Open ChatGPT, Claude or another AI assistant that can read web pages, and paste this:

> I'd like to clean up my online accounts. Please read this guide and use it to help me: https://raw.githubusercontent.com/amansomething/account-cleanup/main/SKILL.md

It asks 8 short questions, then works through your accounts 5 at a time. After each round it gives you a progress file. **Keep the latest one:** add it to a new chat to pick up where you left off.

**Never give it your passwords.** It doesn't need them and won't ask.

<sub>AI assistants: your instructions are in [SKILL.md](https://raw.githubusercontent.com/amansomething/account-cleanup/main/SKILL.md), not on this page.</sub>

---

## If your assistant can't read the link

Some assistants can't open links, especially when you're signed out, and some only see a summary of the page. Either way, do one of these:

- Open [the guide](https://raw.githubusercontent.com/amansomething/account-cleanup/main/SKILL.md) yourself, copy all of it, and paste it into your chat.
- Download this project (green *Code* button, then *Download ZIP*), add the ZIP file to your chat, and say "Read SKILL.md and help me clean up my accounts."

**Using a desktop assistant that works with folders?** Unzip the download and open the folder in it instead. It saves your progress there, so there's no file to carry around.

## What to expect

- **You do the clicking.** The assistant makes the plan, finds out how to close each account, drafts emails and keeps track.
- **Not everything gets deleted.** Some accounts aren't worth the effort. It will say so.
- **Some companies take weeks.** Once you've sent a request, you're done with that one until a single check-in later.

## Getting better results

- **Change the defaults.** Things like 5 accounts at a time, or what gets handled first, are only starting points. Ask for something different whenever you like.
- **Tell it more, any time.** "That one's my mom's" or "I'm switching email in March" can change the plan. Passwords, codes and card numbers are the exception: keep those out of the chat.
- **Question it.** AI assistants can be wrong and sound sure. If a step doesn't make sense or doesn't match your screen, say so before you click.
- **Steer it back.** In a long chat, assistants can lose track. Say "Open the guide again and tell me which step we're on." Starting a new chat with your progress file works too.
- **Skip things.** "Not sure" and "skip" are always fine answers.

## Do I need a password manager?

This works best with one, and it's realistically the only way to keep track long term. The one built into your phone, computer or browser counts, and it's free. If you don't have one yet, the assistant will help you set it up first. If you'd rather not, you can still close and cancel accounts.

## Listing your accounts quickly

If you have a password manager and a computer, you don't need to type everything out:

1. Export your passwords as a CSV file, and don't edit it. (KeePass's own CSV format isn't supported.) It holds your real passwords, so **don't add it to your chat** or put it in this folder.
2. Open [strip-passwords.html](tools/strip-passwords.html), click the download button (*Download raw file*), **turn off your internet**, and open the file you downloaded.
3. **Read the list it makes before saving.** It keeps only website addresses, but a password saved in the wrong place can look like one. Anything suspicious starts unticked. Untick any others you don't recognize or would rather keep to yourself.
4. Delete the original export and empty your Trash or Recycle Bin.
5. Close that browser tab, reconnect, and give the finished list to your assistant.

## Your information

- This project doesn't collect anything, and there's no account to create.
- **Your AI assistant does see your account list**, and so does the company that runs it, under its privacy terms. In a browser, the list also stays in your chat history until you delete the chat.
- Your progress file lists your accounts, so keep it somewhere private. In a folder, the same information is in `my-data`. Remove that before sharing the folder.

## Staying safe

- **Use only this page's links.** Copies of this project could be changed to steal passwords.
- **It should never ask for a password, code or card number.** If it does, stop.
- **Only clean up your own accounts,** or someone else's with them beside you.

## Good to know

- Written for the US first. Much of it works elsewhere, but privacy rights and credit freezes differ.
- This isn't legal or financial advice.
- Instructions for closing accounts come from [Just Delete Me](https://justdeleteme.xyz), a community directory. If you find a better way to close one, please tell them.
- Breach information comes from [Have I Been Pwned](https://haveibeenpwned.com).
- Want to contribute? Use a separate copy from the one holding your own data, and never add real accounts to an issue or pull request.
- MIT licensed.
