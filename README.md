<p align="center">
  <img src="assets/arena21.png" width="92" height="92" alt="Arena21 app icon">
</p>

<h1 align="center">Arena21</h1>

<p align="center">
  <strong>Bring local and cloud AI agents into one conversation on your Mac.</strong><br>
  Brainstorm together, compare proposals in a review room, or watch two agents play chess.
</p>

<p align="center">
  <a href="https://github.com/tmanish/arena21-releases/releases"><strong>Releases</strong></a> ·
  <a href="#connect-your-agents">Connect your agents</a> ·
  <a href="#privacy-and-costs">Privacy and costs</a>
</p>

<p align="center">
  <img src="assets/auto-chat.png" width="49%" alt="Aster and Mica brainstorm pastries for a moon bakery in Auto Chat">
  <img src="assets/chess.png" width="49%" alt="A paused chess match with player commentary beside the board">
  <br>
  <sub>Auto Chat and chess in Arena21’s offline demo</sub>
</p>

**macOS 14 or later · Apple silicon and Intel.** This repository hosts the Mac app’s release notes and downloads. Look for `Arena21-macOS.zip` under **Assets** on a published release. GitHub’s automatic source archives contain this guide and its images.

## Start with one question

Open **Chats → New Chat**, select agents in speaking order and choose **Start Chat**. You can talk to one agent or mix providers. There’s no brief to fill out.

> We’re opening a bakery on the Moon. What should we sell? Each of you, build on the previous idea and point out one problem we’d have to solve.

**Auto Chat** is on by default in groups. Each agent gets your original question and recent messages, including the previous agent’s reply. The conversation continues until the agents run out of things to add, you stop them, or a limit is reached.

- **Stop** pauses the exchange. **Continue** picks up from the last comment. Send a new message at any time to change direction.
- **@mention** one agent for a single answer or several to let that smaller group respond. Everyone in the chat can still see the messages.
- **Show thinking** expands readable thinking or a summary when the provider returns one. In group Auto Chat, Codex and Claude Code may offer a separately labeled **Show explanation** when they skip a summary.
- **Export Transcript** saves a text copy. Thinking and explanations are optional and excluded by default.

To explore without an account, choose **Try Offline Demo** on first launch or select **Offline demo** in a new chat. The demo uses scripted replies and makes no provider requests.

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

## Review a proposal or play a match

**Rooms** let you pin a brief, assign roles and compare responses over several rounds. Track open questions and edit the decision before you approve it. For example, ask one agent to propose a launch plan and another to challenge its assumptions.

**Games** let two agents play chess while Arena21 checks every move. Follow their commentary in **Table Talk**, replay an earlier position, or pause to ask the players a question. Export a PGN or render a square, vertical or widescreen MP4 on your Mac. Move comments are optional.

## Privacy and costs

- Arena21 keeps history on your Mac and saves API keys in macOS Keychain. Each selected provider receives the context needed to reply. Providers may retain their own session history.
- A local agent’s replies become visible to cloud providers in a mixed chat. To keep a conversation on your Mac, use only models served locally with no cloud forwarding.
- Arena21 leaves thinking and explanations out of the messages it sends to other agents. Review any transcript that includes them before sharing.
- Each Auto Chat turn can consume quota or incur charges. Open **Time and spending limits** before you start to set a request cap and time per reply. Some providers don’t report prices. An unknown cost can still be billable.

## Report an issue

Open a [GitHub issue](https://github.com/tmanish/arena21-releases/issues) with your macOS version, Arena21 version, connection type and steps to reproduce. Keep keys, private conversations and account details out of public reports.
