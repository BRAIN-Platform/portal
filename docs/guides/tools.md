---
title: Creating Word Documents and PowerPoint Decks in BRAIN Chat
description: Turn on the Word and PowerPoint tools in the BRAIN Chat Interface and generate downloadable .docx and .pptx files from your conversations
---

# Creating Word Documents and PowerPoint Decks in BRAIN Chat

**BRAIN — BRookhAven INference** provides access to open-weight large language
models hosted on-site at Brookhaven National Laboratory. This guide covers two
document tools in the BRAIN **Chat Interface** that turn a conversation into a
file you can download and edit:

- **Word document generation** — builds a `.docx` report, summary, or memo with
  headings, bullet lists, and tables.
- **PowerPoint Deck Generator** — builds a `.pptx` slide deck, either unbranded
  or on a `.pptx` template that you attach.

This guide shows you how to turn the tools on, write a request, and download the
result in about 5 minutes. The tools are served through the BRAIN MCP server and
are currently in **beta testing**.

For general use of the Chat Interface (managing conversations, attachments,
integrations, and model selection), see the [chat guide](chat.md). For
programmatic access, see the [API guide](api.md); for coding assistants, see
the [coding agents guide](agents.md) and the [VS Code guide](vscode.md).

> **Access** — BRAIN is available only on the BNL network or through the BNL
> VPN. Sign in with your Brookhaven Lab account.
>
> **Data handling** — Prompts, attached files, and model outputs sent to BRAIN
> remain on BNL infrastructure and are never sent to external model providers.
> (Optional features such as Web Search may send queries to an external search
> service; see [Turn On the Tools and Skills](#2-turn-on-the-tools-and-skills).)

## BRAIN endpoints

| Resource | URL |
|---|---|
| Chat Interface | [`https://chat.brain.bnl.gov`](https://chat.brain.bnl.gov) |
| API Service | [`https://api.brain.bnl.gov`](https://api.brain.bnl.gov) |
| API Key Manager | [`https://api.brain.bnl.gov/km/`](https://api.brain.bnl.gov/km/) |

---

## 1. Prerequisites

Make sure you have the following before using the document tools:

- **Access to the BNL network** — Connect on-site or through the **BNL VPN**.
- **A Brookhaven Lab account** — Sign in to the **Chat Interface**
  ([BRAIN endpoints](#brain-endpoints)). No API key is needed.
- **Source material for the file** — The tools build files from what is in the
  conversation: your prompt, files you attach, folder knowledge (files saved in
  an Open WebUI chat folder), and web search results. Gather this before you
  ask for a document or deck.
- **(Optional) A `.pptx` template** — Needed only if you want a branded deck
  (for example, a BNL or group template). **Use `.pptx` for the branded
  template; `.potx` files are not supported.**

---

## 2. Turn On the Tools and Skills

Each document type has two parts, and **both must be on** in the chat where you
want to use them:

| Document | Tool (builds the file) | Skill (guides the model) |
|---|---|---|
| Word | **word document generation** | **Word Document Creation** |
| PowerPoint | **PowerPoint Deck Generator** | **Powerpoint Deck** |

1. Open a chat in the **Chat Interface** and pick a model from the model
   dropdown. **Fast (gemma-4-26b)** works well with both tools.
2. In the message box, click the **Integrations** button. The menu lists
   **Tools**, **Skills**, **Web Search**, **Image**, and **Code Interpreter**.

   ![Integrations menu showing Tools, Skills, Web Search, Image, and Code Interpreter](assets/images/tools-integrations-menu.png)

3. Click **Tools**, then switch on **word document generation**, **PowerPoint
   Deck Generator**, or both.

   ![Tools menu with word document generation switched on](assets/images/tools-word-tool-toggle.png)

4. Click the back arrow, open **Skills**, and switch on the matching skill:
   **Word Document Creation** and/or **Powerpoint Deck**.

   ![Skills menu with Word Document Creation switched on](assets/images/tools-word-skill-toggle.png)

The wrench (tools) and cube (skills) icons in the message box show how many of
each are active: **1** and **1** for Word only, **2** and **2** for both.

> **Tip** — **Web Search** is on by default in the **Integrations** menu, which
> lets the file include current information from the web (check web-sourced
> facts against the cited sources before asking for the document). Because Web
> Search may send queries to an external search service, turn it off when
> working with sensitive content.

---

## 3. Create a Word Document

1. Put the content you need into the chat first — attach files, work inside a
   chat folder with saved knowledge files, or ask questions until the answers
   you want are on screen.
2. Ask for the document in plain language. Say what it should cover and which
   structure you want (sections, decisions, tables). For example:

   ```text
   Create a Word document summarizing both meetings, with decisions and an
   action-item table.
   ```

3. When the file is built, the reply shows **Document ready**, a **View Result
   from create_word_document** line, and a **Download** link to the `.docx`
   file.

   ![Chat reply with Document ready and a download link to the .docx file](assets/images/tools-word-download.png)

4. Click the link to download the file and open it in Microsoft Word.

   ![Generated Word document with headings, decisions, and an action-item table](assets/images/tools-word-output.png)

The tool produces a title, section headings, paragraphs, bulleted lists, and
formatted tables. The file is fully editable, so treat it as a first draft.

---

## 4. Create a PowerPoint Deck

1. Put the content you need into the chat, as for a Word document.
2. Make sure **PowerPoint Deck Generator** and **Powerpoint Deck** are both on.

   ![Tools menu with PowerPoint Deck Generator switched on](assets/images/tools-pptx-tool-toggle.png)

3. Ask for the deck. State the audience, the number of slides, and the topics,
   in order. For example:

   ```text
   Create a 6-slide presentation for club members about Geminids Night: what
   the shower is, date and venue, what to expect based on the peak and Moon
   phase, the program, volunteer needs, and how to prepare.
   ```

4. When the deck is built, the reply shows **Deck ready**, a **View Result from
   create_presentation** line, and a **Download** link to the `.pptx` file. It
   also notes whether the deck is unbranded.

   ![Chat reply with Deck ready, an unbranded-deck note, and a download link to the .pptx file](assets/images/tools-pptx-download.png)

5. Click the link to download the deck and open it in PowerPoint.

   ![Eight slides from the generated presentation: title, welcome, cards, two-column logistics, viewing conditions, program highlights, volunteer statistics, and preparation tips](assets/images/tools-pptx-output.png)

The generator picks a layout for each slide based on the content, such as
cards, two columns, icon lists, and large statistics. It may also add a title
slide and a summary slide on top of the number you ask for.

### Use Your Own Template

By default the deck is **unbranded** (dark theme shown above). To build the
deck on a branded template:

1. Click **`+`** in the message box and attach your `.pptx` template file.
2. Send the deck request **in the same message** as the attachment.

A template attached in an earlier message or chat is not reused. Attach it again
each time you want a branded deck.

---

## 5. Writing Effective Requests

| Do | Why |
|---|---|
| Gather the content first, then ask for the file | The tools format what is already in the conversation; they do not research on their own. |
| Name the structure you want ("an action-item table", "a two-column slide comparing…") | The model maps your wording to tables and slide layouts. |
| Give a slide count and the topics in order | Keeps the deck focused and in the order you present it. |
| Name the audience ("for club members", "for the program manager") | Sets the tone and level of detail. |
| Ask for changes in a follow-up message ("make slide 4 a table") | Each request produces a new file; always download from the latest reply. |

---

## 6. Troubleshooting

| Symptom | Likely Cause | Fix |
|---|---|---|
| The model answers in chat text but no file is created | The tool or the skill is off in this chat | Open **Integrations** → **Tools** and **Skills** and confirm both are on (see [Turn On the Tools and Skills](#2-turn-on-the-tools-and-skills)), then resend the request. |
| Tools menu does not list **word document generation** or **PowerPoint Deck Generator** | Not signed in, or the tools are not yet enabled for your account during beta | Sign in again at the **Chat Interface**. If the tools still do not appear, use the **Contact Support** link in the footer of the BRAIN Portal. |
| Tool call fails, repeats, or stalls on **Preparing…** | The selected model had trouble formatting the tool call | Switch to **Fast (gemma-4-26b)** and resend the request. |
| No **Download** link in the reply | The model rewrote the link as plain text | Expand **View Result from create_…** to find the file, or regenerate the reply. |
| Deck is unbranded even though you have a template | The template was not attached to the same message as the request | Attach the `.pptx` template and send the deck request together. |
| Document contains outdated or wrong facts | The content in the chat was incorrect, or web results were not checked | Correct the content in the chat, check web answers against their sources, then ask for the file again. |
| Request times out or the page does not load | Not connected to the BNL network | Connect to the **BNL network** or **BNL VPN**. |

---

## Quick-Reference Checklist

Use this as a pre-flight check before generating a document or deck:

- [ ] Connected to the BNL network (or BNL VPN)
- [ ] Signed in to the **Chat Interface** at `chat.brain.bnl.gov`
- [ ] Source content is in the chat (attachments, folder knowledge, or checked web results)
- [ ] **Tool** switched on: **word document generation** and/or **PowerPoint Deck Generator**
- [ ] **Skill** switched on: **Word Document Creation** and/or **Powerpoint Deck**
- [ ] (PowerPoint, branded) `.pptx` template attached to the same message as the request
- [ ] File downloaded from the **Download** link and reviewed
