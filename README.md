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
  <a href="#connect">Connect</a> ·
  <a href="#tools">Tools</a> ·
  <a href="https://memolyn.ai/mcp-memory-server">Guide</a>
</p>

# Memolyn MCP server

One shared memory for ChatGPT, Claude, Codex and Claude Code.

Memolyn is a hosted (remote) MCP memory server. Connect each AI you use to one address, and they all read and save the same memory. Plan in one AI, build in another, and stop re-explaining your project in every new chat.

- **Address:** `https://memolyn.ai/mcp`
- **Website:** [memolyn.ai](https://memolyn.ai)
- **MCP Registry name:** `ai.memolyn/memolyn`
- **Price:** Free $0, no card needed. Pro $12 per person a month. [Pricing](https://memolyn.ai/pricing)

There is nothing to install or host. This repository holds the public documentation and the registry entry (`server.json`). The server itself is a hosted service; its source code is not in this repository.

## How it works

<p align="center"><img src="assets/how-it-works.png" alt="ChatGPT, Claude, Codex and Claude Code connect to one hosted Memolyn MCP server. What one AI saves, the others find, and your team can share it." width="100%"></p>

## What you get

- **One memory, every AI.** A decision one AI saves can be found by the others.
- **Made for everyone who uses AI, not only developers.** Connect from the ChatGPT and Claude apps by signing in. No terminal, no config file.
- **Shared with your team.** Memory lives in projects. In a team project, your teammates and the AI each of them connects read the same memory.
- **Sign in, no API key to paste.** Memolyn uses OAuth: your AI opens Memolyn, you choose what to allow, and select Allow connection.
- **You choose the access.** Memory read and write are separate permissions. Documents, meetings and tasks each need their own approval.
- **Scoped to a project.** Every read and write names one project. If the project is unclear, the request fails instead of guessing.
- **More than memory.** The same account and plan include Memolyn Docs, Meetings and Schedule.

## Connect

You need a Memolyn account. [Create one for free](https://memolyn.ai/start).

### Claude

1. In Claude, go to **Customize → Connectors**, select **Add**, then **Add custom connector**.
2. Name it Memolyn, paste `https://memolyn.ai/mcp` and select **Continue**.
3. Keep **Sign in now** and **Register automatically**, select **Add**, then **Allow connection** in Memolyn.

A connector added on claude.ai also works in Claude Code on the same account. Full guide: [Connect Claude](https://memolyn.ai/integrations/claude).

### ChatGPT

1. In ChatGPT on the web, open Plugins, select **Add**, then **Add custom MCP server**.
2. Name it Memolyn, paste `https://memolyn.ai/mcp`, keep OAuth, tick the risk notice and select **Create as a plugin**.
3. Select **Install**, then **Allow connection** when Memolyn opens.

ChatGPT and Codex share plugins, so Codex can use Memolyn too. The custom MCP option may be missing depending on your ChatGPT plan or workspace settings. Full guide: [Connect ChatGPT](https://memolyn.ai/integrations/chatgpt).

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

Unzip the folder and open `START.html`. Each language includes a three-page PDF, three Markdown templates and an Excel tracker for 60 meeting actions. Record what each person agreed to do. Before the next call, check which tasks still need evidence of completion.

압축을 풀고 `START.html`에서 한국어를 선택하세요. PDF 점검표 3쪽, 마크다운 양식 3개, 할 일 60개를 기록할 수 있는 엑셀 파일이 있습니다. 누가 어떤 일을 맡겠다고 했는지 발언을 그대로 적어 보세요. 다음 회의 전에는 완료 근거가 비어 있는 일을 확인하세요.

## Your data

- Export your memories and documents, or delete your account, at any time.
- Not used for training: the [privacy policy](https://memolyn.ai/privacy) lists every AI provider Memolyn sends content to, and none of them uses it for training.
- Connections are encrypted, stored data is encrypted, and every request is checked against your account and the project it names.
- You can disconnect any AI from Memolyn's settings.

## Questions and problems

- Guides: [MCP memory server guide](https://memolyn.ai/mcp-memory-server)
- Something not working, or a client we should document? [Open an issue](https://github.com/memolyn/memolyn-mcp/issues).

Please do not put private memory content, tokens or account details in an issue.

## License

The files in this repository (documentation, `server.json` and images) are under the [MIT License](LICENSE). The Memolyn name and logo are not covered by this license. The hosted Memolyn service and its source code are not part of this repository.
