# WhatsApp in Claude Code: setup guide

With this plugin you can ask Claude about your WhatsApp. Claude can read and search all your chats, old ones too, open photos and files, and send a message when you tell it to.

> **Before you start.** This is a community project. It is not made or endorsed by WhatsApp, Meta or Anthropic. It links to your account like WhatsApp Web does, but in an unofficial way. That may be against WhatsApp's terms and can put your number at risk.
>
> It keeps your messages in a file on your computer. The file is not encrypted. What Claude reads for you goes to the AI model.

## What you need

- **Your phone** with WhatsApp.
- **[Claude Code](https://code.claude.com/docs/en/terminal-guide)** on your computer, with the `claude` command. The desktop app alone does not have that command. The plugin works in a terminal, in VS Code and in the **Code** tab of the desktop app. It does not work on claude.ai or in cloud chats.
- **[Bun](https://bun.sh/docs/installation)**, the program that runs the plugin.
- **[Git](https://git-scm.com/downloads)**, the program that downloads the plugin. If your Mac does not have it yet, the check below offers to install it.

To check, open a **new** terminal window: the app **Terminal** on a Mac, **PowerShell** on Windows. Type `claude --version`, `bun --version` and `git --version`. Each should answer with a number. If one gives an error, install that program and check again in a new window. If you installed one just now, quit Claude and open it again before you go on.

## The easy way

Open Claude Code. In a terminal, type `claude`. In the desktop app, open the **Code** tab and choose **Local**, not **Cloud**. Any folder will do. Then paste this:

> Set up https://github.com/techyrohit2003/whatsapp-claude-plugin for me with read-all on, and link my WhatsApp.

Claude asks for your number and does steps 1 and 2 below for you. You then do steps 3 and 4: restart Claude, ask it to link your WhatsApp, and type the code on your phone.

## Step by step

### Step 1: Install the plugin

Run these two commands in a terminal:

```sh
claude plugin marketplace add techyrohit2003/whatsapp-claude-plugin
claude plugin install whatsapp-channel@whatsapp-claude-plugin
```

You may see "8 userConfig options not yet set". That is fine, you do not need them.

### Step 2: Save your number and turn read-all on

Start a new chat in Claude Code. Type these two commands, one after the other, with your own number. If Claude asks first, say yes.

```text
/whatsapp-channel:access read-all on
/whatsapp-channel:configure 886912345678
```

- **Read-all** lets Claude see every chat, not only the people you allow one by one. Turn it on now, before you link: your phone sends its old chats only while it is being linked.
- **Your number** starts with the country code and has only digits. `+886 912-345-678` becomes `886912345678`: no `+`, no spaces, and no extra `0` in front.

<details>
<summary>The same from a terminal (this is what Claude does in the easy way)</summary>

Go to the plugin's folder. `claude plugin list --json` shows it as `installPath`. Then run:

```sh
bun scripts/access.ts read-all on
bun scripts/provider.ts phone 886912345678
```

</details>

### Step 3: Restart Claude

Close Claude everywhere: the desktop app, every terminal and VS Code. A chat that stays open keeps the old settings, and then no code comes.

On a Mac press Cmd+Q. On Windows right-click the Claude icon near the clock and choose Quit. In a terminal type `/exit`. Then open Claude again.

### Step 4: Link your phone

1. Start a new chat in Claude Code and ask: _"Link my WhatsApp."_ Claude shows a code.
2. On your phone, open WhatsApp and go to **Linked devices**. On an iPhone it is in the **You** tab (**Settings** in older versions), on Android in the **⋮** menu.
3. Tap **Link a device**, then **Link with phone number instead**.
4. Type the code. Your phone then lists a new device: Chrome on Mac OS, whatever computer you have.

Your old chats now come in by themselves. This can take a while. Keep Claude open and your phone online. To see how it is going, ask: _"How much of my WhatsApp history is saved?"_

### Step 5: Try it

Ask Claude, for example:

- _"What's new on WhatsApp?"_
- _"Find where Asha sent her new address."_
- _"What did we plan in the Trip group in March 2024?"_
- _"Show me the photos Ravi sent last month."_
- _"Tell Ravi I will be 10 minutes late."_

Claude first shows you the message and who gets it. Read it before you say yes.

**Use Manual mode to be asked once more by Claude Code itself.** In a terminal, press Shift+Tab until you see `manual mode on`. In the desktop app and in VS Code, choose **Manual** in the mode menu at the message box. In **Auto** mode, the normal start in a terminal and in VS Code, this question does not come. When it asks if it may use `reply`, say yes for this one time only, not "always" or "don't ask again".

## Already linked? Get your old chats

Do this if Claude does not find your old chats. You then linked before version 0.36.0 (25 December 2026), or while read-all was off. Your phone sends its old chats only while it is being linked, so link it once more.

1. Install the newest version. Run these three commands in a terminal, also if you have the original plugin by Rich627:

   ```sh
   claude plugin marketplace remove whatsapp-claude-plugin
   claude plugin marketplace add techyrohit2003/whatsapp-claude-plugin
   claude plugin install whatsapp-channel@whatsapp-claude-plugin
   ```

   Your number, settings and messages stay. Only what you typed in under `/plugin`, for example a voice key, is deleted. Type it in again.

2. Quit Claude completely and open it again. In a new chat, type `/whatsapp-channel:access read-all on`.
3. On your phone, go to **Linked devices**, tap the one this plugin uses and log it out. It is shown as Chrome on Mac OS, whatever computer you have.
4. In Claude, type `/whatsapp-channel:configure reset-auth`. This deletes only the old link. Your settings and saved messages stay.
5. Close Claude everywhere again, open it, and link your phone as in [Step 4](#step-4-link-your-phone).

You would rather not link again? With read-all on, every new message is saved from now on. For older ones, ask for one chat at a time: _"Fetch older messages from the Trip group."_ That works once a new message has been sent or received there, and your phone has to be online.

## Good to know

- **How far back it goes.** Your phone decides how many old chats it sends, and it may not send all of them. Deleted messages do not come back.
- **Old photos and files.** Claude gets one when you ask for it. WhatsApp does not keep them forever. If one is gone there, your phone has to be online and still have it.
- **Where your messages are.** On your computer, in `~/.whatsapp-channel/history.db`, with no day limit (`~` is your home folder). [How to keep less](./USAGE.md#message-history)
- **New messages** come in while a Claude Code chat is open. What people sent while none was open comes in the next time you open one. Open one every few weeks: WhatsApp unlinks a device that was not used for 30 days.
- **A new version.** To get it, run `claude plugin marketplace update whatsapp-claude-plugin` and then `claude plugin update whatsapp-channel@whatsapp-claude-plugin` in a terminal. Then quit Claude and open it again.
- **People who write to you** cannot start anything in Claude, unless you [allow them](./ACCESS.md).
- **Never start Claude with `--dangerously-skip-permissions`**, and never choose the mode **Bypass permissions**, while you use this plugin. Nothing checks then what Claude does, and a message from somebody else could get it to run commands on your computer.

## If something does not work

| Problem                              | What to do                                                                                                                                                                                                                                                                    |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Step 1 says "Cannot add marketplace" | You still have the original plugin by Rich627. Type `claude plugin marketplace remove whatsapp-claude-plugin`, then do [Step 1](#step-1-install-the-plugin) again.                                                                                                            |
| Claude shows no code                 | Wait a few seconds and ask again. Still no code? Do [Step 2](#step-2-save-your-number-and-turn-read-all-on) and [Step 3](#step-3-restart-claude) again. No other Claude Code chat may stay open.                                                                              |
| The phone does not accept the code   | The number in Step 2 has to be the number of this phone, with the country code. Correct it, do [Step 3](#step-3-restart-claude) again and use the new code.                                                                                                                   |
| Claude knows nothing about WhatsApp  | In the desktop app, use the **Code** tab and a **Local** chat. Then type `bun --version` in a new terminal. If that gives an error, install Bun, quit Claude completely, wait 15 minutes and open it again. After a failed start, Claude Code does not try the plugin sooner. |
| Old chats are missing                | Was read-all off while you linked? See [Already linked?](#already-linked-get-your-old-chats) If it was on, your phone did not send them all. Ask for one chat at a time: _"Fetch older messages from the Trip group."_                                                        |
| An old photo or file does not open   | Unlock your phone, put it online and ask again.                                                                                                                                                                                                                               |
| Claude says this device was unlinked | Type `/whatsapp-channel:configure reset-auth`, then do [Step 3](#step-3-restart-claude) and [Step 4](#step-4-link-your-phone) again.                                                                                                                                          |

For anything else, type `/whatsapp-channel:doctor`. It checks your setup and tells you what to fix. There is more under [Troubleshooting](./USAGE.md#troubleshooting).

## Turn it off or remove it

**Turn read-all off:** `/whatsapp-channel:access read-all off`. Claude no longer sees the chats you did not allow. The plugin deletes the saved history after 7 days, but only while a Claude Code chat is open. To delete it now, quit Claude and delete `history.db` and `messages.jsonl` in the folder `~/.whatsapp-channel`.

**Remove everything:**

1. On your phone, go to **Linked devices** and log out Chrome on Mac OS, the plugin's device.
2. Run `claude plugin uninstall whatsapp-channel@whatsapp-claude-plugin` in a terminal.
3. Quit Claude and delete the folder `~/.whatsapp-channel`. Everything the plugin saved is in it. On a Mac the folder is hidden: press Cmd+Shift+. in Finder to see it.
4. What Claude read for you also stays in your old Claude Code chats, until those are deleted.

## More

- [USAGE.md](./USAGE.md): all tools and settings, voice notes as text, two WhatsApp accounts, and other apps such as Codex, Gemini and Cursor.
- [ACCESS.md](./ACCESS.md): read-all in detail, and how to let other people and groups talk to Claude.
- [Cloud API](./docs/cloud-api.md): for a business number, with Meta's official API.
- [SECURITY.md](./SECURITY.md) to report a security problem, [CONTRIBUTING.md](./CONTRIBUTING.md) to help.

This is a fork of [Rich627/whatsapp-claude-plugin](https://github.com/Rich627/whatsapp-claude-plugin). License: [Apache 2.0](./LICENSE).
