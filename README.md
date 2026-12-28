# Account Cleanup

**You probably have a lot more online accounts than you remember.** Paste one message into ChatGPT, Claude or another AI assistant, and it will help you close the ones you don't need and protect the ones you do.

## Start here

1. **Paste this into your AI assistant:**

   ```text
   I'd like to clean up my online accounts. Please read this guide and use it to help me: https://raw.githubusercontent.com/amansomething/account-cleanup/main/SKILL.md
   ```

2. **Answer a few questions.** "Not sure" is always a fine answer.
3. **Take it a few accounts at a time.** Stop whenever you like. It gives you a progress file, so you can pick up later in a new chat. Keep the latest one.

## Stay safe

- **Never share passwords, sign-in codes or card numbers.** It doesn't need them. If it asks for one, stop.
- **Question it.** AI assistants can be wrong and sound sure. If a step doesn't make sense or doesn't match your screen, say so before you click.
- **It will see your list of accounts,** and so will the company that runs it. In a browser, the list stays in your chat history until you delete the chat.
- **Keep your progress file private.** It lists your accounts too.
- **Use only the links on this page.** Copies of this project could be changed to steal passwords.
- **Only clean up your own accounts,** or someone else's with them beside you.

## If the link doesn't work

Some assistants can't open links, especially when you're signed out, and some only see a summary. Either:

- open [the guide](https://raw.githubusercontent.com/amansomething/account-cleanup/main/SKILL.md) yourself, copy all of it and paste it into your chat, or
- download this project (green *Code* button, then *Download ZIP*), add the ZIP file to your chat, and say "Read SKILL.md and help me clean up my accounts."

## Tips

- **Tell it more, any time.** "That one's my mom's" or "I'm switching email in March" can change the plan.
- **Leave some accounts alone.** Not every account is worth the effort of deleting. It will say so.
- **If it loses track,** say "Open the guide again and tell me which step we're on," or start a new chat with your progress file.
- **Use a password manager** if you can. The one built into your phone, computer or browser is free and counts. The assistant can help you set it up.

## Optional: list your accounts faster

If you have a password manager and a computer, a small tool here can turn its export into a list of websites, so you don't have to type them. **The export holds your real passwords, so never add it to your chat.**

<details>
<summary><strong>Show the steps</strong></summary>

1. Export your passwords as a CSV file. Don't edit it, and don't put it in this project's folder. (KeePass's own CSV format isn't supported.)
2. Open [strip-passwords.html](tools/strip-passwords.html) and click the download button (*Download raw file*).
3. **Turn off your internet,** then open the file you downloaded and choose your export.
4. **Read the whole list before saving.** It keeps only website addresses, but a password saved in the wrong place can look like one. Anything suspicious starts unticked. Untick anything else you don't recognize or want to keep private.
5. Delete the export and empty your Trash or Recycle Bin.
6. Close that browser tab, reconnect, and give the finished list to your assistant.

</details>

## Good to know

- There's no account to create, and this project doesn't collect anything.
- Written for the US first. Much of it works elsewhere, but privacy rights and credit freezes differ.
- This isn't legal or financial advice.
- **Using a desktop assistant that works with folders?** Unzip the download and open the folder in it. Your progress is saved in `my-data`, so remove that before sharing the folder.
- **Want to contribute?** Use a separate copy from the one holding your own data, and never put real accounts in an issue or pull request.
- Closing instructions come from [Just Delete Me](https://justdeleteme.xyz), and breach information from [Have I Been Pwned](https://haveibeenpwned.com). If you find a better way to close an account, please tell Just Delete Me.
- MIT licensed.

I made this after cleaning up about 230 saved logins of my own. It's the same process, turned into a guide your AI assistant can follow.

<sub>AI assistants: your instructions are in [SKILL.md](https://raw.githubusercontent.com/amansomething/account-cleanup/main/SKILL.md), not on this page.</sub>
