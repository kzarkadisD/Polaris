<p align="center"><img src="assets/polaris.png" width="96" alt="Polaris icon"></p>

<h1 align="center">Polaris</h1>

<p align="center">A small, dark-blue Windows app for chatting with Claude Code, with no terminal or code editor needed.</p>

> [!IMPORTANT]
> **An unofficial fun project.** Polaris is a hobby app made by one person for fun. It is **not made by, affiliated with,
> endorsed by or supported by Anthropic**. "Claude" and "Claude Code" are trademarks of Anthropic, PBC, and are used here
> only to say what Polaris works with. Please don't contact Anthropic support about Polaris. Open an
> [issue](../../issues) here instead. See the [Disclaimer](#disclaimer).

**Download:** get the latest `Polaris-<version>-setup.exe` from [Releases](../../releases/latest), or the zip if you'd rather not use an installer. See [Install](#install).
This repository holds the downloads and the issue tracker. Polaris's source code is kept private.

## What it does

- Lets you chat with **Claude Code** in its own window. Replies stream in with formatting, code blocks you can copy, lists and tables.
- **Stop Claude any time.** While Claude works, the send button turns into a stop button (a square with a spinning ring). Click it or press **Esc**. Anything that didn't get to run is labelled "not run" or "stopped".
- Claude works in a **folder you choose**. You can change it any time from the folder button at the top.
- **You approve what Claude does.** When Claude wants to run a command, create or edit a file, or open a web page, an approval sheet shows exactly what it will do. If a path goes through a link or a Windows short name, it also shows where the file really is. You can choose:
  - **Allow once**
  - **Always (this chat)**: allowed until you start a new chat
  - **Always (forever)**: never asks again for that kind of action. Remove these any time in **Settings → Permissions**.
  - **Deny**
- An optional **Auto-approve edits** switch lets Claude create and edit files in the working folder without asking. Everything else still asks as usual: commands, including ones that move or delete files, web pages, files outside the folder, and [sensitive files](#how-always-allow-decides-what-counts-as-the-same-thing) such as anything in `.git`. It stays off when the working folder is your whole user folder or a drive, because edits there could change settings and startup files.
- **Attach images, PDFs, Office documents and text files** with the 📎 button, by pasting, or by dropping them on the window:
  - Images: PNG, JPEG, GIF or WebP, up to 5 MB each. BMP, AVIF and ICO images are converted for you, up to 50 MB each
  - PDFs: up to 10 MB
  - Word, Excel and PowerPoint (`.docx`, `.xlsx`, `.pptx`) and OpenDocument (`.odt`, `.ods`, `.odp`): up to 10 MB, with up to 256 KB of text. Claude gets only the text, including comments, notes and hidden sheets, not pictures, charts or formatting. If those matter, save the document as a PDF and attach that
  - Text and code files: up to 256 KB
  - Not supported: older Office files (`.doc`, `.xls`, `.ppt`) and password-protected ones, which you can save as a newer format without a password; also programs, archives, audio, video, and HEIC or TIFF images
  - Up to 10 files and 20 MB per message
- **Pick the model** (Opus, Sonnet or Haiku, shown with their versions) next to the send button. Switching keeps the current chat, and each saved chat remembers its model. **Settings → General → Default model** sets what new chats start with.
- **History**: earlier chats are saved on your PC, encrypted for your Windows account. Open one to read it again and keep going where you left off. You can delete chats one by one or all at once, or switch saving off.
- Sign in with an **Anthropic API key** or with Claude Code's own sign-in. See [Accounts and Anthropic's terms](#accounts-and-anthropics-terms).
- **Settings** (the gear at the top right, or **Ctrl+,**) has everything in one place: General, Themes, Account, Permissions, Chats & privacy, Updates and About.
- Works with the **keyboard and screen readers**: every button and link can be reached with Tab, and the text meets the WCAG AA contrast minimum. Polaris always uses its dark blue look for now; choosing a theme is on the [roadmap](#roadmap).
- A gentle **snowfall** effect, which you can switch off in **Settings → General**. It stays still if Windows animations are off.

## Requirements

- Windows 10 or 11 (64-bit)
- **Claude Code**, installed: <https://claude.com/claude-code>.
  Polaris is only a window. All the work is done by your own copy of Claude Code, which Polaris runs unmodified.
  Polaris finds Claude Code if it's on your PATH, in its default install location, or installed as the extension for VS Code or Cursor.
- One way to sign in (see [Accounts and Anthropic's terms](#accounts-and-anthropics-terms)):
  - an **Anthropic API key** (recommended), or
  - Claude Code's own sign-in, which needs a **paid Claude plan** (Pro, Max, Team or Enterprise)

  **The free Claude plan doesn't include Claude Code, so it can't be used with Polaris.** Without a paid plan, use an API key: it's pay as you go, with no subscription.

## Accounts and Anthropic's terms

In **Settings → Account** you choose how Polaris signs in:

- **Anthropic API key (recommended).** Works without a Claude subscription: usage is pay as you go, billed to your own [Claude Console](https://console.anthropic.com/) account.
  Anthropic asks third-party apps to use API keys, so this is the choice that clearly follows their guidance.
  Polaris encrypts your key with Windows (DPAPI, so only your Windows account can decrypt it) and stores it in `%APPDATA%\Polaris`.
  Claude Code gets the key through a small helper that decrypts it only at the moment it's needed. The key is never written to a file in plain text,
  put on a command line or placed in an environment variable, so the commands Claude runs can't simply read it.
- **Claude Code's own sign-in.** Polaris uses whatever Claude Code is already signed in with on your PC, for example your Claude plan.
  This needs a paid plan that includes Claude Code (Pro, Max, Team or Enterprise); the free plan doesn't. Until Claude's first answer, Polaris shows a short note about this on the welcome screen.
  Anthropic's terms allow you to sign in to the unmodified Claude Code program with your own subscription.
  Their guidance for third-party apps, though, is to use API key authentication rather than subscription sign-in.
  If you choose this option, make sure your use fits [Anthropic's terms](https://code.claude.com/docs/en/legal-and-compliance).

In both cases:

- Polaris never sees, stores or asks for your Claude password or login tokens. Signing in to a Claude account always happens in Claude Code's own sign-in flow.
- Polaris doesn't pay for, resell or route anyone's usage. Each person uses their own account and is billed under their own agreement with Anthropic.
- You're responsible for following [Anthropic's terms and usage policies](https://code.claude.com/docs/en/legal-and-compliance).

## Install

### With Setup (recommended)

1. Download `Polaris-<version>-setup.exe` from the [Releases](../../releases/latest) page and open it. Windows may warn you first: see ["Windows protected your PC"](#if-something-gets-in-the-way) below.
2. Read the short page about what Polaris is and what it needs, then choose a folder. The suggested one, `%LOCALAPPDATA%\Programs\Polaris`, is right for most people.
   Setup doesn't need administrator rights. It refuses folders where Polaris couldn't update itself, such as Program Files or a network drive, and warns about the Desktop, Downloads, OneDrive and temporary folders.
3. Tick **Add a desktop shortcut** if you want one, and click **Install**. Polaris is added to the Start menu.

**Already using the zip version?** Close Polaris first. If it's in `%LOCALAPPDATA%\Programs\Polaris`, Setup replaces it there. If it's somewhere else, choose that folder in Setup, or delete the old folder afterwards. Your settings, API key and chats are kept either way.

**To uninstall,** go to Windows **Settings → Apps → Installed apps**, find Polaris and choose **Uninstall**. It removes only Polaris's own files, and asks whether to delete your settings, saved API key and chats too. If you say no, they're kept. Claude Code is never touched.

### With the zip

1. Download `Polaris-<version>-windows-x64.zip` from the [Releases](../../releases/latest) page.
2. Unzip it into `%LOCALAPPDATA%\Programs` (the zip holds a `Polaris` folder, so you get `%LOCALAPPDATA%\Programs\Polaris`). You can paste that path into File Explorer's address bar. It's a folder in your user profile: no administrator rights are needed, and Polaris can update itself there.
3. Run `Polaris.exe`. To get a desktop shortcut, right-click it and pick *Show more options → Send to → Desktop*.

**Unzipped it somewhere else?** If Polaris finds itself in a place that causes trouble, it offers to move itself with one click. Those places are Program Files, a temporary folder (for example if you opened the zip without extracting it), Downloads, the Desktop, OneDrive, the root of a drive, or a folder it can't write to. **Move Polaris** copies it to `%LOCALAPPDATA%\Programs\Polaris`, restarts it from there, updates your shortcuts and adds it to the Start menu. It then removes only its own files from the old place.

### If something gets in the way

**"Windows protected your PC"?** Polaris isn't code-signed, because certificates cost money, so Windows
SmartScreen warns about it the first time. Click **More info → Run anyway**.

**"Polaris couldn't start" or "Failed to resolve Python.Runtime.Loader.Initialize"?** Windows marks files from a
downloaded zip as "from the internet", and that stops Polaris's window from loading. Since 1.1.1 Polaris clears
that mark from its own files when it starts. If it can't, because the folder isn't writable, right-click the zip,
choose **Properties**, tick **Unblock**, and extract it again into a folder in your user profile.

## Updates

Polaris can update itself from this repository's [Releases](../../releases):

- **Automatically:** Polaris checks for a new version once a day, also while it's open. If there is one, it downloads it in the background, and a banner offers **Restart to update** once it's ready. If you close Polaris first, the banner comes back at the next start.
  When Polaris starts, it shows that it's downloading a new version, or that you're on the latest one. These messages fade after a few seconds; an update that's waiting stays in **Settings → Updates**, with a dot on the gear. If an update doesn't work, the reason is there too.
- **Manually:** open **Settings → Updates** (the gear at the top right) and click **Check for updates**.
  You can also choose there when Polaris checks by itself: **When Polaris starts**, **Once a day** or **Never**.
- **Clean reinstall:** **Reinstall** in the same place downloads a fresh copy of **This version** or the **Previous version** and replaces all of Polaris's own files. Your settings, API key and chats are kept. If you download one but never restart to apply it, the download is removed the next time Polaris starts.

The download is checked against the SHA-256 checksum GitHub publishes for it, then unpacked next to the app. When you click **Restart to update**,
Polaris closes, swaps in the new version and reopens. The previous version is kept next to it as `Polaris.previous`.
Your settings in `%APPDATA%\Polaris` aren't touched. The check only contacts GitHub, and nothing about you or your chats is sent.
If Polaris is in a folder it can't write to, such as `Program Files`, the banner links to the release page instead.

## How "always allow" decides what counts as the same thing

| Claude wants to… | "Always" covers… |
|---|---|
| Run a command | Commands starting with the same program, e.g. every `ffmpeg …`. For `git`, only the same git command, e.g. every `git status …` |
| Create or edit a file | Files inside the current working folder |
| Open a web page | That website |
| Anything else | That tool |

For safety, "Always" isn't offered for the following. They can only be allowed once:

- Commands that chain or nest other commands: `a; b`, `a | b`, `a > file`, `$(…)`, and PowerShell `(…)` or `{…}`
- Programs that can run any code or other programs, such as `python`, `node`, `npm`, `powershell`, `cmd`, `bash`, `wsl`, `ssh`, `make`, `docker` or `Start-Process`, and scripts
- Programs that can delete, overwrite or send files, such as `rm`, `del`, `mv`, `Copy-Item` or `curl`
- `git` commands that can run other programs or lose work, such as `git push`, `git reset`, `git config` or `git -c …`
- Files outside the working folder, including files reached through a link that leads out of it
- Any file edits when the working folder is your whole user folder, a folder above it or a drive. Pick a project folder to use "Always" there
- Files that can change settings or make code run later: anything in a dot-folder or dot-file (`.claude`, `.git`, `.vscode`,
  `.mcp.json`, …), anything under `AppData`, PowerShell profiles, and `CLAUDE.md`. This also applies when Windows' short names are used for them

If "Always" isn't offered, the approval says why. Rules you saved in an older version that are now too broad, such as every `git` command or file edits in your whole user folder, stop working, and Polaris asks again.

Your settings, "forever" rules and encrypted API key (if you add one) are stored in `%APPDATA%\Polaris`.

## Security

- **Everything asks first.** Claude can't change files, open web pages or run commands that change something without your approval, unless you created an "Always" rule. **Auto-approve edits** lets only file edits in the working folder through, never commands. Claude Code runs some actions that only read, such as opening a file in the working folder, without asking.
  Claude can be misled by things it reads (web pages, files), so read each request and use "Always (forever)" sparingly.
- **Approval sheets are hard to approve by accident.** For the first moment after a sheet appears, approve clicks are ignored, and Enter only counts after a full second.
  So a keypress meant for the message box can't approve anything. Invisible or text-reversing characters in a request are shown as `⟦U+…⟧`, and long content says how much is hidden.
- **Claude's replies can't run code in the window.** Everything is escaped before it's shown, and links only open `http`/`https` addresses in your normal browser.
- **Attachments are checked by their contents, not their names.** Polaris only accepts real images, PDFs, Office and OpenDocument files, and text; anything else (programs, archives and other binary files) is refused. SVG and HTML files count as text, so Claude reads them but the window never displays them.
  - Office documents are never opened in Office. Polaris takes out their text itself, within fixed size limits, and ignores macros, links and embedded files.
  - The page reads the files you pick, paste or drop. Polaris never opens a file path the page sends it.
  - File names are shown as plain text, with hidden characters made visible.
  - Dropping something on the window can never open it in the window.
  - Text in an attached file reaches Claude like anything else it reads. If a file tries to talk Claude into doing something, Claude still has to ask you first.
- **Chat history stays on your PC.** It's saved in `%APPDATA%\Polaris\history`, encrypted with Windows DPAPI so only your Windows account can read it.
  - Attachments aren't stored there, only their names.
  - Deleting a chat removes Polaris's copy. Claude Code also keeps its own conversation files (in `%USERPROFILE%\.claude`), which Polaris doesn't manage.
- **The model choice is limited to a fixed list** (Opus, Sonnet, Haiku). Nothing else reaches Claude Code's command line.
- **Updates** come only from this repository's releases over HTTPS. Each download is checked against GitHub's SHA-256 checksum, and unsafe zip contents are refused.
- **Builds use pinned dependency versions,** and each release lists the SHA-256 checksums of its files.

Found a security problem? Please [open an issue](../../issues), leaving out exploit details if it's serious, and it will be looked at quickly.

## Roadmap

Planned, in no particular order. Plans can change, and there are no dates.

- **Your language.** Polaris in more languages than English, following your Windows display language, with a choice in Settings.
- **Themes.** A choice of looks in Settings, including a light one and following your Windows setting.

Ideas and requests are welcome in [Issues](../../issues).

## Disclaimer

- **A fun, hobby project.** Polaris is a personal project shared for free, as is. It isn't a product or a service,
  and there's no company behind it.
- **Not official.** Polaris is not made by, affiliated with, endorsed by, sponsored by or supported by Anthropic.
  "Claude", "Claude Code" and "Anthropic" are trademarks of Anthropic, PBC. They're used here only to describe
  what Polaris works with. Polaris has its own name and icon and does not use Anthropic's logos.
- **It only puts a window in front of Claude Code.** Polaris starts your own installed, unmodified copy of Claude Code. It doesn't
  include, change or redistribute Claude Code, and it doesn't talk to Anthropic's servers itself.
- **Your account, your responsibility.** You sign in with your own API key or your own Claude Code sign-in. Any usage
  and costs are between you and Anthropic, under [Anthropic's terms](https://code.claude.com/docs/en/legal-and-compliance)
  and usage policies, which you agree to follow. Polaris never collects, stores or shares Claude passwords or login
  tokens, and it doesn't resell or route anyone's usage.
- **Claude can act on your PC.** With your approval, Claude can run commands and change files in the folder you choose.
  Read approval requests before you allow them, keep backups of anything important, and use "Always (forever)" carefully.
- **No warranty.** Polaris is provided "as is", without warranty of any kind. See the [license](LICENSE).
  You use it at your own risk.
- **Anthropic, if you'd like something changed,** for example the name, wording or anything else, please
  [open an issue](../../issues) and it will be fixed quickly, or the project will be taken down if you ask.

## License

Polaris is released under the [MIT license](LICENSE). This applies to Polaris itself and its icon only. It grants no rights to Anthropic's trademarks or software.
