# Pico Dev for VS Code

**One chat for all your coding agents.** Pico Dev puts **Antigravity (agy)**, **Claude Code**, **Codex** and
**OpenCode** in one sidebar inside VS Code. They share one chat UI, one chat list and one settings screen. You can
use them one at a time or all at once.

It is the VS Code version of the [Pico Dev Android app](https://github.com/HassanDevo/Pico-Dev), with the same look,
animations and features, adapted to the editor. With **Connect phone**, the app on your phone can use the agents
running here (the same chats on both), and the [Pico Dev Companion](https://github.com/HassanDevo/picodev-browser-extension) Chrome extension lets agents use your
real browser.

**Install:** [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=HassanDevo.picodev) · [Open VSX](https://open-vsx.org/extension/HassanDevo/picodev) (for VSCodium, Cursor, Windsurf and other VS Code
based editors). Or search **Pico Dev** in the Extensions view.

![Pico Dev next to the editor: a chat about the open file, with the file attached as a chip](media/screenshots/vscode-chat.png)

<p>
  <img src="media/screenshots/vscode-chat-list.png" width="49%" alt="The chat list with every agent's chats">
  <img src="media/screenshots/vscode-choose-agents.png" width="49%" alt="First start: choose your agents">
</p>

---

## Supported agents

| Agent | What Pico Dev uses | You need |
|---|---|---|
| **Antigravity (agy)** | The Antigravity CLI's hub, the same backend as the Antigravity IDE | `agy`, signed in to your Google account |
| **Claude Code** | The `claude` CLI | `claude`, signed in (Claude subscription or API key), or a custom Anthropic-compatible provider |
| **Codex** | The `codex` CLI (`app-server`) | `codex`, signed in with ChatGPT or an API key |
| **OpenCode** | The `opencode` CLI (`opencode serve`) | `opencode` with at least one provider configured |

You only need the agents you want to use. On first start Pico Dev asks which ones to show.

- **Install the CLIs from Pico Dev:** each agent's *Account & CLI* page shows the version and sign-in state, and has
  Install / Update buttons that install the vendor's official build.
- **Custom CLI locations:** set them under *Settings → Agents*.
- **Antigravity chat history:** Pico Dev shows your **Antigravity IDE** history by default. You can switch to the
  Antigravity app's history, or the agy CLI's, under *Settings → Antigravity → Chat history*.

## Features

### Chat
- **Live replies:** streaming answers, collapsible thinking, and a card for every tool call (commands, file edits with
  diffs, searches, web fetches, MCP calls) with its status, output and duration.
- **Approvals and questions:**
  - Allow once, always, or deny.
  - Answer the agent's multiple-choice questions.
  - Review plans before they run.
- **Rich content:**
  - Markdown with syntax-highlighted code.
  - **LaTeX math** (KaTeX).
  - **Mermaid diagrams**.
  - Tables, images and links.
- **Run code blocks:** ▶ runs a shell block in an *Pico Dev* terminal. Long output and diffs open in an editor tab.
- **Edit and retry:** edit an earlier message and continue from there, or regenerate a reply. With Claude Code you
  can also restore the files changed since that message.
- **Queue messages:** send while the agent is still working; your message waits its turn.
- **Per-chat controls:** model, reasoning effort, thinking, permission mode and fast mode, depending on what the
  agent supports.
- **Models with usage limits:** the model picker shows each plan's remaining quota (5-hour and weekly windows) and
  when it resets.
- **Slash commands:** each agent's own commands plus your custom commands. A *global context* can be added to every
  message.
- **Compaction:** when a conversation is compacted, a *Context Memory* card shows the summary at the point where it
  happened.
- **Subagents:**
  - Claude Code subagents and Antigravity subagent chats appear nested under their chat in the sidebar.
  - Open one to read its full run (read-only).
  - Background agents show live status, then their final report.

### Built into VS Code
| What | How |
|---|---|
| Selection → chat | Select code: the composer offers it as a chip (`file.ts:12-30`), included by default; ✕ removes it |
| Add selection / file | `Ctrl+Alt+K` (`Cmd+Alt+K` on macOS), or right-click → *Add Selection to Pico Dev Chat* / *Add to Pico Dev Chat* (editor, editor tab, explorer: files and folders) |
| `@` mentions | Type `@` in the composer: open editors first, then workspace files and folders (fuzzy) |
| Drag and drop | Drag files or folders from the explorer onto the chat (hold `Shift`, as in every VS Code webview) |
| Paste images | Paste a screenshot straight into the composer |
| Focus the chat | `Ctrl+Alt+G` (`Cmd+Alt+G`); new chat with `Ctrl+Alt+N` (`Cmd+Alt+N`) while the chat has focus |
| Chats side by side | ⋮ → *Open in editor tab*: each chat in its own tab, the sidebar keeps working |

### Chat list
- **One list:** chats of every agent together, with agent tabs, grouped by project folder.
- **Search:** finds titles and what was said in the chats.
- **Chat actions:** rename, archive, fork, delete, and export as **Markdown** or **standalone HTML**.
- **New chats:** a project picker, with the current workspace folder first.
- **Power button:** stops the bridge and the agents when you are done.

### Settings, all inside the sidebar
No trips to the VS Code settings page. Everything is in Pico Dev's own settings:
- **Agents:** choose which agents to show and where their CLIs are.
- **Each agent's own pages:** account and CLI, models, MCP servers, and more. For Claude Code, for example:
  permissions, `CLAUDE.md` memory, plugins and custom providers.
- **MCP servers for every agent:**
  - Server status, tool counts, Test and Refresh.
  - One-tap **presets** (see below), or add any stdio / HTTP / SSE server.
- **Chat:** custom slash commands and global context.
- **Themes:** 25 built-in themes, light / dark / follow VS Code, and custom themes.
- **Bridge and connection.**

### Built-in MCP servers
Pico Dev runs a few MCP servers of its own on `127.0.0.1`. Add any of them to any agent with one tap on its MCP page:

| Preset | What the agent can do |
|---|---|
| **Notes & To-dos** | Read and edit your notes and to-do lists. Pico Dev has a Notes screen for them too. |
| **Theme** | Create, change and switch Pico Dev themes |
| **Jarvis** | Let Jarvis hand tasks to your agents (see below) |
| **Browser** | Control Chrome through the Pico Dev Chrome extension |
| **Plugin Developer** | Build, package, install and test Pico Dev plugins |
| **Custom Plugin MCP** | Use an installed plugin's skills and tools |
| **Stitch** | Google Stitch UI design (your API key) |
| **Google Flow** | Veo and Imagen through the DeepX Chrome extension |

### Jarvis mode
A manager chat that works with your other agents:
- **Delegates:** it breaks a mission into tasks and assigns them to Antigravity, Claude Code, Codex or OpenCode chats.
- **Watches progress:** it follows each task, answers approvals and questions by your policy, and reports back.
- **Shows you everything:** a command strip with mission progress, a task board, event cards in the chat, an
  activity overlay and a Jarvis panel.
- **Your choice:** pick the Jarvis agent and model, its personality, the approval policy, and whether Jarvis chats
  appear in the list.

There is no voice on the desktop; everything else works like the app.

### Browser control: the Pico Dev Chrome extension
- **Your real browser:** agents can use Chrome (or Brave / Edge) through the bundled Pico Dev Chrome extension and
  the *Browser* MCP.
  - The tools: tabs, page reading, clicks and typing, forms, screenshots, JavaScript, console and network logs,
    dialogs and file uploads.
- **Limits you control:**
  - Agents only act in tabs of the **“Pico Dev” tab group**.
  - Any other tab asks you first.
  - Banking, payment and password-manager sites are blocked by default; the blocklist is editable.
  - A tab can be locked while the agent works on it, so stray clicks don't interfere.
- **Private connection:** Chrome talks to VS Code through **Chrome native messaging** and a per-user local socket.
  There is no open network port.
- **Setup:** *Settings → Browser*. Install [Pico Dev Companion](https://chromewebstore.google.com/detail/picodev-browser-extension/kbdjcdlfeoijcchepbldpldeaeijgibi) from the Chrome Web Store, then
  *Register with Chrome*. Without the Web Store: open the extension folder there and *Load unpacked* it in
  `chrome://extensions`.
- **Needed for:** the *Browser* MCP and plugins that use the browser (for example Google Flow). Everything else works
  without it. The VSIX ships a copy; its source is the [Pico Dev Companion](https://github.com/HassanDevo/picodev-browser-extension) repository.

### Connect phone: use these agents from your phone
- **What the phone gets:** the [Pico Dev Android app](https://github.com/HassanDevo/Pico-Dev) shows the same chats as this sidebar, live, with every
  agent, its subagents, images and files. A chat started on one side continues on the other.
- **Files both ways:** the app's Files screen gets a *This phone* tab next to this PC's files, to copy and move files
  and folders between them.
- **Terminal (optional):** with *Allow terminal from phone* on, the app's terminal and Run configurations open on this
  PC. Off by default.
- **Setup, once:**
  1. Turn on this PC's SSH server. *Settings → Connect phone* checks it and shows the steps: Linux `openssh-server`,
     macOS *System Settings → General → Sharing → Remote Login*, Windows *Settings → Optional features → OpenSSH
     Server* (and set the Wi-Fi to *Private*).
  2. *Settings → Connect phone → Start pairing* shows a 6-digit code for 2 minutes and announces this PC on the Wi-Fi.
  3. In the app: *Settings → Connect to PC → Add a PC*, pick this PC (or type the address shown here), type the code.
- **Security:**
  - The code is checked with SPAKE2: someone on the Wi-Fi cannot learn or guess it offline.
  - The phone logs in over SSH with its own key; no password is stored on the phone.
  - Its key is limited to reading the bridge token and tunnels to the bridge and hub ports (a shell only with the
    terminal option).
  - Nothing else listens on the network: the pairing port and its announcement exist only while pairing is open.
  - *Phones allowed: One* (the default) replaces the old phone when a new one pairs. *Remove* takes a phone's key out
    and restarts the bridge with a new token, ending a connection it has open.
  - On Windows, for an administrator account, adding the key asks for one admin (UAC) prompt: the key goes in
    `C:\ProgramData\ssh\administrators_authorized_keys`, as Windows' SSH server requires.
- The protocol: [docs/connect-to-pc-protocol.md](https://github.com/HassanDevo/Pico-Dev/blob/master/docs/connect-to-pc-protocol.md) in the app's
  repository.

### Custom plugins
- **Compatible with the app:** Pico Dev plugins work here too. They are skills plus optional MCP tools.
- **Install:** from a ZIP, or from GitHub repositories (two community repositories are included), with update checks.
- **Use skills:** in any chat with `/plu:<plugin>:<skill>`. The popup browses plugins first, then that plugin's
  skills.
- **Plugin tools:** they reach your agents as an MCP server.
- **Build your own:** with the *Plugin Developer* MCP. Ask an agent to write, package, install and test a plugin for
  you.

---

## Getting started

1. Install Pico Dev from the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=HassanDevo.picodev) or [Open VSX](https://open-vsx.org/extension/HassanDevo/picodev).
2. Install at least one agent CLI: `agy`, `claude`, `codex` or `opencode` (or use *Install* in Pico Dev's settings).
3. Click the **Pico Dev** icon in the activity bar.
4. Pick the agents you want to use, then sign in to each one in its own CLI or from its *Account & CLI* page.
5. Start a chat. Pick the project folder, model and agent, then type.

Pico Dev starts its local bridge automatically. All VS Code windows share one bridge, so chats keep running while you
switch windows.

## Commands

| Command | Default key |
|---|---|
| Pico Dev: New Chat | `Ctrl+Alt+N` / `Cmd+Alt+N` (chat focused) |
| Pico Dev: Focus Chat Input | `Ctrl+Alt+G` / `Cmd+Alt+G` |
| Pico Dev: Add Selection to Pico Dev Chat | `Ctrl+Alt+K` / `Cmd+Alt+K` (editor focused) |
| Pico Dev: Add to Pico Dev Chat | explorer / editor / tab context menu |
| Pico Dev: Open This Chat in an Editor Tab | |
| Pico Dev: Restart Bridge | |
| Pico Dev: Show Logs | |

## VS Code settings

Almost everything is configured inside Pico Dev. Only the local ports and the default agent are VS Code settings:

| Setting | Default | What it is |
|---|---|---|
| `picodev.bridgePort` | `1244` | Port of Pico Dev's local bridge (`127.0.0.1`) |
| `picodev.hubPort` | `1245` | Port of the Antigravity hub the bridge starts |
| `picodev.mcpPort` | `1246` | Port of the built-in MCP servers |
| `picodev.defaultAgent` | `AGY` | Agent picked for a new chat |

## Privacy and security

- **Local only:**
  - The bridge, the Antigravity hub and the built-in MCP servers listen on `127.0.0.1` only.
  - Every request needs a secret token that is stored in your home folder.
  - Web pages are refused: there is no CORS, and any request carrying an `Origin` header is rejected.
- **No telemetry:** Pico Dev does not collect or send usage data.
- **Your agents talk to their own providers:** Google, Anthropic, OpenAI, or your OpenCode provider, exactly as
  their CLIs do.
- **Pico Dev's own network requests:**
  - Plugin repositories on GitHub (listing and update checks).
  - Official CLI installers, only when you press *Install* or *Update*.
  - Images that appear in chats.
- **The agy binary is never modified.** On the desktop Pico Dev starts it as it is.
- **Source included:** the source code of the extension and of its bridge ships inside the package.
  [ARCHITECTURE.md](ARCHITECTURE.md) explains every process, port, file and permission.

## Platforms

Bridge binaries are included for **Linux** (x64, arm64), **macOS** (Intel, Apple silicon) and **Windows** (x64).
32-bit systems are not supported.

Pico Dev is developed and tested mostly on Linux. The Chrome extension's native connection works on Linux and macOS;
on Windows it uses a named pipe and the registry, and has not been tested on a Windows PC yet.

## Known limitations

- No voice (Jarvis voice and dictation are phone-only).
- Antigravity cloud agents are not shown.
- The phone app's terminal MCP and Android-only tools are not part of the desktop version.
- With several VS Code windows open, the first window runs the built-in MCP servers, Jarvis, plugins and the browser
  link for all of them.
- *Connect phone* is tested on Linux. On macOS and Windows it is written for them (the SSH key file, the admin prompt,
  the Wi-Fi announcement) but not tested on a real PC yet; if the phone does not list the PC, type the address shown in
  *Settings → Connect phone*.

## Troubleshooting

- **An agent shows as unavailable:** open *Settings → that agent → Account & CLI*. It shows whether the CLI was
  found, its version and sign-in state, and offers Install / Sign in.
- **Nothing loads:** run **Pico Dev: Show Logs**, then **Pico Dev: Restart Bridge**.
- **A port is taken:** change `picodev.bridgePort`, `picodev.hubPort` or `picodev.mcpPort`, then restart the bridge.

## Related projects

Pico Dev comes in three parts that link to each other:

| Project | What it is | Repository |
|---|---|---|
| **Pico Dev** (Android app) | The coding agents, a Linux terminal, an editor and a browser on your phone. With **Connect to PC** it also uses the agents of a PC that runs Pico Dev for VS Code. | [HassanDevo/picodev](https://github.com/HassanDevo/Pico-Dev) |
| **Pico Dev for VS Code** | The same agents and chat in a VS Code sidebar. Its **Connect phone** lets the app on your phone use them. | [HassanDevo/picodev-vscode](https://github.com/HassanDevo/picodev-vscode) · install: [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=HassanDevo.picodev), [Open VSX](https://open-vsx.org/extension/HassanDevo/picodev) |
| **Pico Dev Companion** (Chrome extension) | Lets agents in Pico Dev for VS Code use your real Chrome. Not needed by the Android app, which has its own browser. | [HassanDevo/picodev-browser-extension](https://github.com/HassanDevo/picodev-browser-extension) · install: [Chrome Web Store](https://chromewebstore.google.com/detail/picodev-browser-extension/kbdjcdlfeoijcchepbldpldeaeijgibi) (or *Load unpacked* from Pico Dev for VS Code) |

## Links

- Pico Dev Android app: <https://github.com/HassanDevo/Pico-Dev>
- This extension's source and issues: <https://github.com/HassanDevo/picodev-vscode>
- Install: [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=HassanDevo.picodev) · [Open VSX](https://open-vsx.org/extension/HassanDevo/picodev)
- Pico Dev Companion (Chrome extension): <https://github.com/HassanDevo/picodev-browser-extension>
- For reviewers and contributors:
  - [ARCHITECTURE.md](ARCHITECTURE.md): how it works and where everything is.
  - [BUILDING.md](BUILDING.md): how to build and package it.

## License

[GPL-3.0](LICENSE)
