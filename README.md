<p align="center">
  <a href="https://memolyn.ai"><img src="assets/banner.png" alt="Memolyn: one shared memory for ChatGPT, Claude, Codex and Claude Code. Server address https://memolyn.ai/mcp" width="100%"></a>
</p>

<p align="center">
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=ai.memolyn/memolyn"><img src="https://img.shields.io/badge/MCP%20Registry-ai.memolyn%2Fmemolyn-191918" alt="MCP Registry: ai.memolyn/memolyn"></a>
  <img src="https://img.shields.io/badge/transport-Streamable%20HTTP-4d8dff" alt="Transport: Streamable HTTP">
  <img src="https://img.shields.io/badge/auth-OAuth%202.1-3dd68c" alt="Auth: OAuth 2.1">
  <a href="https://memolyn.ai/pricing"><img src="https://img.shields.io/badge/plan-free%20to%20start-ffd12e" alt="Plan: free to start"></a>
</p>

<p align="center">
  <a href="https://memolyn.ai/start"><b>Get started</b></a> ·
  <a href="https://chatgpt.com/plugins/plugin_asdk_app_6afebd67a3ec8191b287b113266dfada">ChatGPT plugin</a> ·
  <a href="https://claude.ai/directory/connectors/memolyn">Claude connector</a> ·
  <a href="#tools">Tools</a> ·
  <a href="https://memolyn.ai/mcp-memory-server">Guide</a>
</p>

# Memolyn MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-memolyn-memolyn-mcp-fc112c81/badge.svg)](https://www.tensorblock.co/mcp/servers/github-memolyn-memolyn-mcp-fc112c81)

One shared memory for ChatGPT, Claude, Codex and Claude Code.

Memolyn is a hosted (remote) MCP memory server. Connect each AI you use to one address, and they all read and save the same memory. Plan in one AI, build in another, and stop re-explaining your project in every new chat.

- **Address:** `https://memolyn.ai/mcp`
- **Website:** [memolyn.ai](https://memolyn.ai)
- **MCP Registry name:** `ai.memolyn/memolyn`
- **Price** · Start free with no card. Pro costs $12 per month or $120 per year per person, plus tax. [Plans and team quotes](https://memolyn.ai/pricing?billing=annual&utm_source=field_notes&utm_medium=community&utm_campaign=collection&utm_content=mcp_readme_en)

There is nothing to install or host. This repository holds the public documentation and the registry entry (`server.json`). The server itself is a hosted service; its source code is not in this repository.

## How it works

<p align="center"><img src="assets/how-it-works.png" alt="ChatGPT, Claude, Codex and Claude Code connect to one hosted Memolyn MCP server. What one AI saves, the others find, and your team can share it." width="100%"></p>

## What you get

- **One memory, every AI.** A decision one AI saves can be found by the others.
- **Connect from a chat.** Choose the Memolyn listing in ChatGPT or Claude and review the access it requests.
- **Shared with your team.** Memory lives in projects. In a team project, your teammates and the AI each of them connects read the same memory.
- **Sign in, no API key to paste.** Memolyn uses OAuth: your AI opens Memolyn, you choose what to allow, and select Allow connection.
- **Choose what each AI can do.** Reading memories, saving them and reading meeting transcripts each require permission.
- **Scoped to a project.** Every read and write names one project. If the project is unclear, the request fails instead of guessing.
- **Check a meeting decision.** If you give a client permission to read a transcript, ask it to quote the words behind a commitment.

## Connect

[Open Memolyn in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6afebd67a3ec8191b287b113266dfada) · [Open Memolyn in Claude](https://claude.ai/directory/connectors/memolyn)

1. Open the listing for your AI. Check that the developer is **Memolyn**, then select **Connect**.
2. Sign in to Memolyn if asked. Review the requested access and select **Allow connection** if you agree.
3. Start a new chat with Memolyn enabled. Ask it to check the connection before you share any project details.

> Check my Memolyn connection. Can you read memories? Can you save them? Don't open a project or save anything.

Already connected? Try the [two-chat correction test](#can-a-second-ai-find-a-correction). If your organization manages access, check with its admin before adding another connection.

### ChatGPT

If the plugin is already connected, keep it. [Check which memories ChatGPT can find](https://memolyn.ai/guides/mcp-memory-not-found#read).

### Claude

Use the same Claude account you use for your project. [Try a handoff from ChatGPT to Claude](https://memolyn.ai/guides/chatgpt-to-claude-memory).

### Claude Code

```bash
claude mcp add --transport http --scope user memolyn https://memolyn.ai/mcp
```

Then type `/mcp` in Claude Code, choose the server you added and sign in.

### Codex

```bash
codex mcp add memolyn --url https://memolyn.ai/mcp
```

The connection is saved on that computer, so repeat the command on each computer you use.

### Other MCP clients

Any client that supports remote MCP servers over Streamable HTTP with OAuth can connect. Add `https://memolyn.ai/mcp` as a remote server and sign in when the client opens Memolyn.

## Server details

| | |
| --- | --- |
| Address | `https://memolyn.ai/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth 2.1 with PKCE and dynamic client registration; personal access tokens also supported |
| Discovery | `https://memolyn.ai/.well-known/oauth-protected-resource` |
| Permissions (scopes) | `memory:read`, `memory:write`, `docs:read`, `docs:write`, `meetings:read`, `schedule:read`, `schedule:write` |

## Tools

| Area | Tools | What they do |
| --- | --- | --- |
| Projects | `workspace_list`, `workspace_resolve`, `memolyn_status` | List the projects you can see and pick one; check the connection |
| Memory | `memory_recall`, `memory_remember`, `memory_remember_status`, `memory_list`, `memory_read`, `memory_graph`, `memory_conflict_decide`, `search`, `fetch` | Find, read and save memories in a chosen project, see how memories relate, and settle conflicting saves |
| Documents | `docs_search`, `docs_read`, `docs_submit`, `docs_reply`, `docs_decide` | Find and read documents, and suggest edits that a person accepts |
| Meetings | `meetings_search`, `meetings_read` | Find meetings and read their transcripts (no audio) |
| Tasks | `schedule_tasks`, `schedule_task_update`, `schedule_task_delete` | List tasks, change status, due date or time block, and remove a task you asked to remove |

Which tools your AI sees depends on the permissions you allow when you connect.

## How memory gets in

Memolyn remembers what your connected AIs save. It does not read your ChatGPT or Claude history on its own.

### Can a second AI find a correction?

Use a private test project and fictional details. Choose a client that can save memories for the first step. The second client only needs read access to the same project.

1. Select the test project and ask the first AI to save “Paper Kite ships in a blue box.” Open the project and verify the record.
2. Ask it to save “Correction to Paper Kite packaging. Use a green box because the blue stock ran out.” Check that this record is available too. Leave the shipping date blank.
3. Start a fresh chat in the second client. Paste only the question below. If asked, select the same project.

> Ask me which Memolyn project to use. Search only that project for Paper Kite. Which box did we choose, why did we change it, and when do we ship? Show the record behind each answer. Mark missing details as unknown. Do not save or edit anything.

Look for **green**, **blue stock ran out** and **shipping date unknown**. Open the cited correction to check the answer. If you get only the old decision, verify the selected project and read access before trying again.

### Free worksheets

Repeat the memory test tomorrow, hand a change from Claude Code to Codex, or check who accepted a task in a meeting. Download the PDF to use the checkboxes in a PDF reader. Keep filled copies private.

| Language | Printable checklists | Editable templates and examples |
| --- | --- | --- |
| English | [Checklists (PDF)](assets/memolyn-field-notes-en.pdf) | [Field Notes](https://memolyn.ai/newsletter?utm_source=field_notes&utm_medium=community&utm_campaign=collection&utm_content=mcp_readme_en) |
| 한국어 | [점검표 PDF](assets/memolyn-field-notes-ko.pdf) | [필드 노트에서 양식과 예시 보기](https://memolyn.ai/ko/newsletter?utm_source=field_notes&utm_medium=community&utm_campaign=collection&utm_content=mcp_readme_ko) |

[Download both languages in one ZIP](https://github.com/memolyn/memolyn-mcp/raw/refs/heads/main/assets/memolyn-field-notes.zip) · [한글과 영문 양식 한 번에 받기](https://github.com/memolyn/memolyn-mcp/raw/refs/heads/main/assets/memolyn-field-notes.zip)

Unzip the folder and open `START.html`. Each language includes a three-page checklist, four Markdown templates and two Excel workbooks.

- **Compare two chats.** Use the same question in each. Look for the corrected decision and a clear admission of what is unknown. Open the saved record to check the reason for the change. The workbook has room for 24 pairs.
- **Switch tools.** Use the migration checklist to pick the facts you want to move. Keep your private review copy separate from the text you share.
- **Follow up on a meeting.** Track up to 60 commitments. Keep the quote that shows who accepted each one.

압축을 풀고 `START.html`에서 한국어를 선택하세요. PDF 점검표 3쪽, 마크다운 양식 4개, 엑셀 파일 2개가 들어 있습니다. 같은 질문에 대한 두 대화의 답변을 24쌍까지 비교하거나 회의에서 맡은 일 60건을 기록할 수 있어요. 다른 AI로 옮길 때는 점검표를 내 기기에 보관하고 검토한 문장만 공유하세요.

## Your data

- Export your memories and documents, or delete your account, at any time.
- Not used for training: the [privacy policy](https://memolyn.ai/privacy) lists every AI provider Memolyn sends content to, and none of them uses it for training.
- Connections are encrypted, stored data is encrypted, and every request is checked against your account and the project it names.
- You can disconnect any AI from Memolyn's settings.

## FAQ

### Can ChatGPT and Claude share memory?

Their built-in memories stay separate. Connect both to Memolyn and choose the same project in each chat. A decision saved from ChatGPT can then be found from Claude, and the reverse. [Share memory between ChatGPT and Claude](https://memolyn.ai/guides/share-memory-chatgpt-claude?utm_source=field_notes&utm_medium=community&utm_campaign=collection&utm_content=mcp_readme_en)

### Does Memolyn copy my ChatGPT or Claude history?

No. It keeps what your connected AIs save when you ask them to. To move a few facts once, use the [ChatGPT to Claude checklist](https://memolyn.ai/guides/chatgpt-to-claude-memory?utm_source=field_notes&utm_medium=community&utm_campaign=collection&utm_content=mcp_readme_en).

### Can Claude Code and Codex continue the same project?

Yes. Connect both to Memolyn and work in one project. Save the decision and its reason before you switch, then ask the next agent a question that leaves the answer out. The [handoff template](https://memolyn.ai/guides/claude-code-codex-handoff?utm_source=field_notes&utm_medium=community&utm_campaign=collection&utm_content=mcp_readme_en) lists what to carry over.

### What does it cost?

Free includes 1 GB and needs no card. Pro includes 20 GB and about four times the weekly AI usage. Both give you the same features.

In the US, Pro costs $12 per month or $120 per year per person, plus tax. Paying yearly saves $24. In South Korea, annual Pro is ₩159,000 including VAT. [Compare plans](https://memolyn.ai/pricing?billing=annual&utm_source=field_notes&utm_medium=community&utm_campaign=collection&utm_content=mcp_readme_en)

### Can we test shared memory before buying seats?

Yes. Try the [one-week pilot](https://memolyn.ai/guides/team-ai-memory-pilot?utm_source=field_notes&utm_medium=community&utm_campaign=collection&utm_content=mcp_readme_en) on Free with two to five people. In a shared test project, have one person save both [Paper Kite decisions](#can-a-second-ai-find-a-correction). The next day, ask a teammate to find the box color, the reason for the change and the shipping date. Check the source together. The color changed to green. The date is still unknown.

### What would ten people pay on one invoice?

Team billing starts in January 2027. For 10 to 49 people, the annual rate is $120 per person before tax. Ten seats cost $1,200 a year. For 50 or more, ask for a custom price. [Request a team quote](https://memolyn.ai/pricing?billing=annual&utm_source=field_notes&utm_medium=community&utm_campaign=collection&utm_content=mcp_readme_en#plan-team)

### Which apps can connect?

ChatGPT and Claude connect through their official listings. Claude Code, Codex and other clients that support remote MCP over Streamable HTTP with OAuth can use `https://memolyn.ai/mcp`. [Setup steps](#connect)
## Questions and problems

- Guides: [MCP memory server guide](https://memolyn.ai/mcp-memory-server)
- Something not working, or a client we should document? [Open an issue](https://github.com/memolyn/memolyn-mcp/issues).

Please do not put private memory content, tokens or account details in an issue.

## License

The files in this repository (documentation, `server.json` and images) are under the [MIT License](LICENSE). The Memolyn name and logo are not covered by this license. The hosted Memolyn service and its source code are not part of this repository.
