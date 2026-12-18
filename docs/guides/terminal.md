---
title: Using Terminal in BRAIN Chat
description: Execute shell commands, manage files, and run multi-step workflows with Open Terminal in BRAIN Chat
---

# Using Terminal in BRAIN Chat

**BRAIN — BRookhAven INference** integrates **Open Terminal** (*Terminal Mode*)
into BRAIN Chat, allowing models hosted at Brookhaven National Laboratory to
work directly inside a real Linux computing environment. Rather than only
generating code snippets in conversation text, Open Terminal provides an
agentic workspace where the model — and you — can run shell commands, create
and inspect files, install packages, and complete multi-step workflows.

This guide covers how Open Terminal differs from Code Interpreter, how to
activate the BRAIN-provided system terminal and use the side-by-side **Files**
and **Shell** panels, which BRAIN models to select, and troubleshooting. For
general chat features, see [Using BRAIN Chat](chat.md); for local command-line
coding assistants, see [Using Coding Agents with BRAIN](agents.md); for direct
REST and Python access, see [Using the BRAIN API](api.md).

> **Access** — BRAIN is available only on the BNL network or through the BNL
> VPN. Sign in with your Brookhaven Lab account.
>
> **Data handling** — Prompts, model outputs, and files in BRAIN's system
> terminal remain on BNL infrastructure and are never sent to external model
> providers. (Commands that fetch external URLs or install packages from public
> registries make outbound network requests from the container.)

## BRAIN endpoints

| Resource | URL |
|---|---|
| Chat Interface | [`https://chat.brain.bnl.gov`](https://chat.brain.bnl.gov) |
| API Service | [`https://api.brain.bnl.gov`](https://api.brain.bnl.gov) |
| API Key Manager | [`https://api.brain.bnl.gov/km/`](https://api.brain.bnl.gov/km/) |

---

## 1. Overview

In [Open WebUI](https://docs.openwebui.com/features/open-terminal/), BRAIN Chat
and Open Terminal work together as an **agentic harness** that separates the
conversation control layer from the execution environment:

- **Control layer (BRAIN Chat / Open WebUI)** — manages your conversation
  context, model selection, and tool-calling loop.
- **Execution layer (Open Terminal)** — provides a Linux workspace where the
  model can inspect directories, run commands, read outputs, recover from
  errors, and iterate until a task is verified.

### 1.1 Key Capabilities

- **Real Linux workspace** — connects to an isolated container managed on BRAIN
  infrastructure, allowing the model to execute shell commands and scripts
  directly.
- **Persistent, shareable files and data** — unlike ephemeral code sandboxes,
  files, datasets, and scripts remain saved in the workspace so you or your
  team can continue working with them across future chats.
- **Flexible tooling and package installation** — comes pre-installed with
  common development and scientific tools (such as Python, Node.js, Git, and
  FFmpeg), and can install missing user-space libraries on demand.
- **Side-by-side file browser, previews, and live shell** — browse directories,
  upload or download files, preview documents and web apps, and open an
  interactive shell right beside your chat.

### 1.2 Open Terminal vs. Code Interpreter

BRAIN Chat offers both **Code Interpreter** (toggled under
[Integrations](chat.md#22-integrations)) and **Open Terminal**:

| Feature | Code Interpreter | Open Terminal (Terminal Mode) |
|---|---|---|
| **Execution scope** | Runs self-contained Python snippets | Executes **any language, script, or Linux shell command** |
| **Environment &amp; storage** | Ephemeral; suited for quick calculations or single plots | **Persistent workspace on a container volume**, usable across chats and shareable with teams |
| **Software installation** | Restricted to pre-installed Python libraries | Can **install packages and CLI tools on demand** (within container permissions) |
| **Workspace interface** | Inline code output and plots in chat replies only | Side-by-side **Files** browser, inline document/web previews, **Ports** view, and interactive **Shell** |

For upstream architectural details, see the
[Open WebUI Open Terminal documentation](https://docs.openwebui.com/features/open-terminal/).

---

## 2. Using the BRAIN System Terminal

Open BRAIN Chat ([BRAIN endpoints](#brain-endpoints)) and sign in. BRAIN Chat
provides a pre-configured system terminal (**`terminalA`**) that is ready to
use without installing any local software.

### 2.1 Enable Terminal in the Prompt Box

In the prompt box (to the right of **Integrations** and **Web Search**), click
the **Terminal** button (cloud icon) to toggle Terminal mode on or off and
select **`terminalA`** under **SYSTEM**.

![BRAIN Chat Terminal selector in the prompt box](assets/images/brain-chat-terminal-toggle.png)

When **`terminalA`** is active (indicated by the checkmark in the dropdown and
the `terminalA` label in the prompt box), the model can run commands and read
or write files in your Linux workspace. Per-command tool-permission controls
(`Allow` / `Deny`) are not enabled on BRAIN Chat, so commands execute
automatically while Terminal mode is turned on.

To view the workspace alongside your conversation, open the right-side panel
(click the **Controls** icon in the upper-right corner of the chat window if
the panel is closed) and select the **Files** tab:

![BRAIN Chat right-side Files panel](assets/images/brain-chat-terminal-pannel.png)

### 2.2 Manage and Preview Workspace Files

The **Files** tab acts as an interactive file browser for your terminal's
working directory (`Home` by default). You can search filenames and file
contents using the **Search files and contents** bar, refresh the directory
listing, change the sort order, or drag and drop files and folders directly
from your computer onto the panel.

Click the **`⋯`** (actions) button in the upper-right corner of the **Files**
toolbar to open the file-management menu:

![BRAIN Chat Files panel actions menu](assets/images/brain-chat-terminal-pannel-functions.png)

The menu provides the following actions:

| Item | Purpose |
|---|---|
| **New Folder** | Create a new folder in the current directory. |
| **New File** | Create a new empty file in the current directory. |
| **Upload** | Upload one or more files from your computer to the current directory. |
| **Upload Folder** | Upload an entire folder while preserving its directory structure. |
| **Download** | Download selected files or folders to your computer. |
| **Show Hidden Files** | Toggle visibility of dotfiles and hidden directories (such as `.git` or `.bashrc`). |

After you upload files — or after the model generates scripts, plots, or
reports — they appear in the **Files** list with their sizes and per-file
`⋯` action menus:

![Uploaded files listed in the BRAIN Chat Files panel](assets/images/brain-chat-terminal-filelist.png)

Click any file in the list to open an inline preview inside the **Files** panel
(supporting PDFs, source code and plain text, Markdown, CSV/Excel spreadsheets,
Word and PowerPoint documents, images, and sandboxed HTML):

![Inline PDF preview in the BRAIN Chat Files panel](assets/images/brain-chat-terminal-filepreview.png)

To return from the file preview to the directory listing, click the **Back**
(`<`) arrow in the upper-left navigation bar of the **Files** panel
(highlighted in yellow below), or click **Home** in the file path bar:

![Back button to return from file preview to the file list](assets/images/brain-chat-terminal-filepreview_back.png)

### 2.3 Open the Interactive Shell

At the bottom of the **Files** panel — just below **Ports**, which tracks web
services listening inside the workspace — click **`>_ Terminal`** (highlighted
in yellow below) to expand the interactive terminal drawer:

![Terminal button at the bottom of the Files panel](assets/images/brain-chat-terminal-pannel-terminal.png)

Expanding **`>_ Terminal`** opens a live **`>_ Shell`** session connected to
your workspace, where you can run Linux commands directly, inspect processes,
or test scripts alongside the model:

![Expanded interactive Linux shell in the BRAIN Chat panel](assets/images/brain-chat-terminal-pannel-terminal2.png)

> **Note** — Because BRAIN's system terminal runs inside an unprivileged
> container environment, kernel-level operations such as audit logging may
> print benign warnings (for example, `sudo: unable to send audit message:
> Operation not permitted`) or restrict root-only actions. Use user-space
> installation flags (such as `pip install --user <package>` or Python virtual
> environments) when adding libraries.

---

## 3. Model Selection & Example Use Cases

### 3.1 Choosing a BRAIN Model for Terminal Workflows

Open Terminal relies on native tool calling across multi-turn loops: the model
must plan commands, inspect terminal output, recover from errors, and verify
files. Choose a model from the BRAIN Chat model selector (see
[Model Selection](chat.md#24-model-selection) in the Chat guide) that matches
the complexity of your task:

- **Complex multi-step engineering, debugging, and data workflows:** Select
  **Ultra** (`nemotron-3-ultra-550b`) or **Super** (`nemotron-3-super-120b`).
  Larger reasoning models with long context windows (`512K`–`1M` tokens) handle
  long command outputs, multi-file edits, and iterative error recovery most
  reliably.
- **Routine scripting, file organization, and quick inspections:** **Fast**
  (`gemma-4-26b`, default), **Standard** (`gpt-oss-120b`), or **Thinking**
  (`muse-glimmer-30b`) work well for straightforward shell and file tasks. Use
  **Fast** or **Thinking** when your prompt also includes images.
- **Models to avoid with Terminal:** Do not select specialized models such as
  **BNL-Internal** (intended for SBMS policy questions), image-generation-only
  models, or embedding models.

> **Important** — Available models on BRAIN evolve over time. Always treat the
> model selector in BRAIN Chat as the authoritative list of active models, and
> switch to a larger reasoning model (**Super** or **Ultra**) if a smaller
> model fails to invoke terminal tools consistently.

### 3.2 Example Use Cases

Open Terminal is best suited for occasional, self-contained exploratory tasks
rather than long-term storage for work files or primary development. For
example, you can optionally use it for:

- **Exploratory data analysis and quick plots** — upload a small CSV, log, or
  sample dataset to draft Python analysis scripts, test plots, or summarize
  results, then download any outputs you want to keep.
- **Ad-hoc document inspection and conversion** — temporarily upload a set of
  PDFs, Word documents, or notes to search across files, extract tables, or
  convert formats.
- **Quick prototyping and script testing** — test small scripts, try out
  packages, or run quick checks in an isolated Linux environment without
  setting up a local environment first.
- **Lightweight previews** — prototype a small HTML/JavaScript visualization or
  local web preview directly inside BRAIN Chat.

> **Tip** — If you want terminal-based coding agents (`claude`, `codex`, or
> `opencode`) or IDE tools working directly on files on your **own** workstation
> or BNL server via the BRAIN API, see [Using Coding Agents with BRAIN](agents.md)
> and [Using BRAIN Models in VS Code Chat](vscode.md).

---

## 4. Security and Data Handling

> **Security** — Follow these precautions when working with Open Terminal:
> - **Commands execute automatically.** Per-command tool-permission controls
>   (`Allow` / `Deny`) are not enabled on BRAIN Chat, so the model runs shell
>   commands automatically when Terminal mode is active. Keep prompts clear and
>   scoped, inspect command output and workspace files, and toggle **Terminal**
>   off in the prompt box when you do not want commands executed.
> - **Never store secrets in workspace files.** Do not place passwords, SSH
>   private keys, or plaintext `BRAIN_API_KEY` values inside shared or
>   persistent terminal directories, scripts, or shell startup files.
> - **Download important outputs.** Save finished scripts, figures, and reports
>   to your computer using **Download** in the **Files** panel so you retain a
>   copy independent of container maintenance.
>
> **Sensitive data** — Even though BRAIN's system terminal runs on BNL
> infrastructure, follow BNL's
> [Artificial Intelligence Policy](https://intranet.bnl.gov/itd/ai-policy.php)
> (*internal link*) and your data-classification rules when uploading files or
> running workloads in Terminal mode.

---

## 5. Troubleshooting

| Symptom | Likely Cause | Fix |
|---|---|---|
| Model prints shell commands in text instead of executing them | Terminal is toggled off in the prompt box, or the selected model missed a tool call | Click the **Terminal** button (cloud icon) in the prompt box and confirm a checkmark appears next to `terminalA`, or switch to a larger reasoning model such as **Super** (`nemotron-3-super-120b`) or **Ultra** (`nemotron-3-ultra-550b`). |
| Right-side **Files** or **Shell** panel is not visible | Right drawer is closed or displaying the **Controls** tab | Click the **Controls** icon at the top right of the chat window, select the **Files** tab, and click **`>_ Terminal`** at the bottom of the panel to open the shell. |
| Stuck in file preview inside the **Files** panel | File preview replaces the folder view until navigated back | Click the **Back** (`<`) button in the upper-left corner of the **Files** panel (or click **Home** in the file path bar). |
| `sudo` or system package install reports `Operation not permitted` | Container restricts privileged operations for security | Install packages in user space instead (for example, `pip install --user <pkg>` or inside a Python `venv` in your home directory). |
| Attaching an image in chat fails while Terminal is active | Selected model does not support vision inputs | Switch to a vision-capable model such as **Fast** (`gemma-4-26b`) or **Thinking** (`muse-glimmer-30b`), or upload the image via the **Files** panel so scripts can process it by file path. |

### Reporting a Problem

If an issue with BRAIN Chat Terminal persists, use the **Contact Support** link
in the footer of the BRAIN landing page. Include the Open WebUI version
(**Settings → About**), the selected model, which terminal was active (for
example, `terminalA`), and any error message shown. Do not include passwords,
API keys, or other secrets.

---

## Quick-Reference Checklist

Use this as a pre-flight check before starting a Terminal workflow in BRAIN Chat:

- [ ] Connected to the BNL network (or BNL VPN) and signed in to BRAIN Chat
- [ ] Enabled **Terminal** (for example, `terminalA`) in the prompt box
- [ ] Selected an appropriate tool-capable model (**Fast** for routine tasks; **Super** or **Ultra** for complex multi-step workflows)
- [ ] Opened the right-side **Files** panel to upload inputs, preview files, or expand **`>_ Terminal`**
- [ ] Kept secrets out of workspace files and toggled **Terminal** off when automatic command execution is not needed
- [ ] Downloaded important generated scripts, plots, and reports to your computer
