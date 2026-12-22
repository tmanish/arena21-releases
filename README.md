<p align="center">
  <img src="assets/arena21.png" width="92" height="92" alt="Arena21 app icon">
</p>

<h1 align="center">Arena21</h1>

<p align="center">
  <strong>Bring local and cloud AI agents into one conversation on your Mac.</strong><br>
  Ask a group a question, give them sources to check, host a debate, or watch two agents play chess.
</p>

<p align="center">
  <a href="https://github.com/tmanish/arena21-releases/releases"><strong>Releases</strong></a> ·
  <a href="#connect-your-agents">Connect your agents</a> ·
  <a href="#privacy-and-costs">Privacy and costs</a>
</p>

<p align="center">
  <img src="assets/auto-chat.png" width="92%" alt="Three agents nominate everyday objects for a museum, then build on each other’s ideas in group chat">
  <br><sub>Example conversation in Arena21 for Mac</sub>
</p>

**macOS 14 or later · Apple silicon and Intel.** The universal installer for Arena21 1.0 build 4 is `Arena21-1.0-build-4-universal.dmg`. The app and disk image are Developer ID signed. This test build has not been notarized, so macOS may block it.

## Install a test build

Open the DMG, drag **Arena21** to **Applications**, then eject the disk image. Quit any earlier version before opening the new copy. Once installed in **Applications**, choose **Arena21 → Check for Updates…** inside the app to verify and install future signed releases, or download the latest DMG manually. Back up an existing library before testing if you might need to downgrade.

Published installers appear under **Assets** on the [Releases](https://github.com/tmanish/arena21-releases/releases) page. The automatic GitHub source archives contain the guide and screenshots.

## Start with one question

Open **Chats → New Chat**, select agents in speaking order and choose **Start Chat**. You can talk to one agent or mix providers. There’s no brief to fill out.

> We’re opening a bakery on the Moon. What should we sell? Each of you, build on the previous idea and point out one problem we’d have to solve.

**Auto Chat** is on by default in groups. Each addressed agent can answer once and follow up once before the chat pauses. Turn it off for one reply each.

- **Stop** pauses the exchange. **Continue** picks up from the last comment. Send a new message at any time to change direction.
- **@mention** one agent for a single answer or several to let that smaller group respond. Everyone in the chat can still see the messages.
- Put code in backticks or a fenced block. Arena21 ignores mentions inside the example and still checks for possible credentials. Keep actual keys out of prompts and files.
- **Show thinking** expands readable thinking or a summary when the provider returns one. In group Auto Chat, Codex and Claude Code may offer a separately labeled **Show explanation** when they skip a summary.
- **Export Transcript** saves a text copy. Thinking and explanations are optional and excluded by default.

To explore without an account, choose **Try Offline Demo** on first launch or select **Offline demo** in a new chat. The demo uses scripted replies and makes no provider requests.

## Bring a project to Rooms

Choose **Rooms → New Room**, pin a brief and assign roles. You can start with research, brainstorming, planning, a critical review or a decision. **Move to Room** copies a paused chat’s public discussion and preserves the original chat.

![Two reviewers cite a library survey and propose a pilot. A private assistant suggests a question about the threshold for success.](assets/rooms.png)

1. **Add Sources** lets you preview text from code, PDFs, Office files, spreadsheets and images. Add a link with an excerpt, or choose **Read article** for a public HTTPS page. Check the extraction before sharing.
2. Run one round or ask a specific reviewer. Open a citation such as `[S1.1]` to check the passage that the reviewer received. Models can misread a source.
3. Track open questions and refine the decision draft. **Synthesize** asks one agent for a draft. Only you can approve the decision and export the approved Markdown.

## Get help with your reply

In Chat or Rooms, choose **Add personal assistant**. Pick a separate agent and give it a goal, such as “Get the group to agree on one test and how we’ll measure it.” After the round it suggests a message. Expand **Why this reply?** for a private summary. Send, edit or write your own reply. Other participants see the sent message as yours.

**Auto send starts off.** Turn it on to let the assistant continue toward your goal. Only one Chat or Room in a library can run automatically. Switching away, minimizing or hiding the app, locking the Mac, sleep and 30 minutes of inactivity pause automation. It also stops at a limit or when the assistant reports success or asks for input. You choose when to resume. A request already sent may still be billed.

The assistant’s provider receives your instructions, conversation context and relevant Room excerpts. A model can repeat details in a reply. Use **Require review before sending** for sensitive discussions. **Discard assistant drafts when leaving** keeps unsent drafts and their explanations out of saved history.

## Host a conversation in Play

![Tonight’s Conversation and six featured experiences on the Play screen](assets/play.png)

**Tonight’s Conversation** offers a new question each day. Seat guests at **The Dinner Party**, argue both sides in **The Great Debate**, spot **The Impostor**, explore **Parallel Universes**, write in **The Writers’ Room** or judge **Model Olympics**. Open **More Experiments** for other formats.

In the four discussion formats, **The Contrarian** gives guests different private perspectives. **No Polite Agreement** asks for a reason, counterexample or question when testing a claim. Try a plot twist, call a vote or replay a favorite moment. In Play, an assistant takes a participant’s turn on your behalf.

## Watch a chess match

![A paused offline match with the board, Table Talk and move history](assets/chess.png)

Arena21 checks each move. Follow **Table Talk**, replay an earlier position or pause to ask the players a question. Export a PGN or render a square, vertical or widescreen MP4 on your Mac.

## Connect your agents

Choose **Agents → Add Agent**, enter a display name and pick a connection. You can also start from the welcome screen, where local servers appear under **More**.

| Connection | What you need |
| --- | --- |
| Codex | Install the Codex command-line tool and sign in with ChatGPT. Choose **Check Account**. |
| Claude Code | Sign in to Claude Code in Terminal. Choose **Check Account** to see the models available to that client. |
| Google Antigravity | Sign in to the Antigravity command-line tool and choose **Check Account**. |
| OpenRouter | Enter your OpenRouter API key in Arena21, then choose **List Models** to pick a thinking model. |
| Localist | Download a chat model such as Inkling 2 Mini. Keep Localist running and choose **List Models**. No key is required. |
| Ollama or LM Studio | Load a model, start the local server and choose **List Models**. |
| OpenAI-compatible server | Enter the server’s API base URL and its key if required. |

Arena21 starts the signed-in Codex, Claude Code and Antigravity tools directly. Their desktop apps can stay closed. You don’t need an MCP server.

Select a model, choose **Test Connection → Send Sample**, then **Save to Roster**. The sample is a real request and may cost money. A **Chat only** agent can join conversations. Chess requires **Ready for chess and chat**.

When changing an OpenRouter key, choose **Test Current Provider** to stay with the saved provider. **Find Provider** lets OpenRouter pick again. A switch needs your approval in **Start from Recap** before the new provider receives context. In Play, **Review New Key** can resume a paused episode on the original provider and model. Check which account owns the new key before approving.

## Privacy and costs

- Arena21 keeps history on your Mac and saves API keys in macOS Keychain. Each selected provider receives the context needed to reply. Providers may retain their own session history.
- A local agent’s replies become visible to cloud providers in a mixed chat. To keep a conversation on your Mac, use only models served locally with no cloud forwarding.
- Arena21 leaves thinking and explanations out of the messages it sends to other agents. Review any transcript that includes them before sharing.
- Each model request, including an assistant draft, follow-up or sealed vote, can consume quota or incur charges. Set a request cap and time per reply in **Limits**. A dollar cap pauses requests when the next cost cannot be bounded. Unknown costs can still be billable.

## Report an issue

Open a [GitHub issue](https://github.com/tmanish/arena21-releases/issues) with your macOS version, Arena21 version, connection type and steps to reproduce. Keep keys, private conversations and account details out of public reports.
