# MCP in Martlet

**Status:** Partial
**Last Updated:** 2026-11-13
**Audience:** Developers and coding agents
**Last verified:** 2026-11-13 against 5f40af2d9 (root overview and page map only; MCP feature details belong to the separate MCP pages)
**Code:** `src/Martlet.Mcp/Program.cs`, `src/Martlet.Mcp.Protocol/McpServer.Discovery.cs`

Martlet speaks the Model Context Protocol in both directions:

- **As a client** ([Tools while you talk](mcp-apps#tools-while-you-talk-mcp-client)): MCP
  servers on your PC give Martlet tools it can use while you talk.
- **As a server** ([Use Martlet from an AI assistant](mcp-start-here#use-martlet-from-an-ai-assistant)
  and [Local MCP control](mcp-start-here#local-mcp-control-windows)): `Martlet.Mcp` lets an AI
  assistant (GitHub Copilot, Claude, VS Code or any MCP client) make and change
  characters, change settings, drive the desktop window and run Martlet's
  diagnostics.

## Pages

`thinking_pool_check` checks exponential retry waits and the final failed
request. `memory_status.upkeep` shows when failed memory tidying has stopped
and gives its error. See [Thinking and models](mcp-thinking) and
[Apps, home and memory](mcp-apps).

One page for each area of `martlet_guide` (the server's own guide, which lists the tools by these areas):

| Page | What it covers |
| --- | --- |
| [Start here](mcp-start-here) | Connecting an assistant, the server, its flags, verifying changes and extending the server. |
| [Characters](mcp-characters) | Making, changing and checking characters: personalities, looks, voices, motions and touch. |
| [Settings](mcp-settings) | Settings, prompts, shared settings and the recommended setup. |
| [The app's window](mcp-app-window) | Driving the desktop window: `ui_*` tools, the character window and the notification area. |
| [Diagnostics and logs](mcp-diagnostics) | Doctor, logs, latency and the Linux and macOS companion app. |
| [Voice and listening](mcp-voice) | Voices, listening, voice recognition, singing, echo and the talk window. |
| [Thinking and models](mcp-thinking) | Thinking, the Thinking pool, models, vision and context. |
| [Computers, network and accounts](mcp-network) | Your computers, hosts, the network, accounts, sign-in and sharing. |
| [Apps, home and memory](mcp-apps) | MCP servers Martlet uses, the terminal, Discord, messaging, smart home, memory, reminders, check-ins and app guides. |
| [Other](mcp-other) | Situations, greetings, search and other checks. |

## Old links

Before, all of this was on this one page. A link to one of its old sections lands here; the section is now on the page in the list.

- <a name="use-martlet-from-an-ai-assistant"></a>[`#use-martlet-from-an-ai-assistant`](mcp-start-here#use-martlet-from-an-ai-assistant): [Start here](mcp-start-here)
- <a name="connect-an-assistant"></a>[`#connect-an-assistant`](mcp-start-here#connect-an-assistant): [Start here](mcp-start-here)
- <a name="flags"></a>[`#flags`](mcp-start-here#flags): [Start here](mcp-start-here)
- <a name="what-an-assistant-sees"></a>[`#what-an-assistant-sees`](mcp-start-here#what-an-assistant-sees): [Start here](mcp-start-here)
- <a name="characters"></a>[`#characters`](mcp-start-here#characters): [Start here](mcp-start-here)
- <a name="settings"></a>[`#settings`](mcp-start-here#settings): [Start here](mcp-start-here)
- <a name="a-running-martlet-follows-the-changes"></a>[`#a-running-martlet-follows-the-changes`](mcp-start-here#a-running-martlet-follows-the-changes): [Start here](mcp-start-here)
- <a name="limits"></a>[`#limits`](mcp-start-here#limits): [Start here](mcp-start-here)
- <a name="tools-while-you-talk-mcp-client"></a>[`#tools-while-you-talk-mcp-client`](mcp-apps#tools-while-you-talk-mcp-client): [Apps, home and memory](mcp-apps)
- <a name="terminal"></a>[`#terminal`](mcp-apps#terminal): [Apps, home and memory](mcp-apps)
- <a name="thinking-longer"></a>[`#thinking-longer`](mcp-thinking#thinking-longer): [Thinking and models](mcp-thinking)
- <a name="thinking-pool"></a>[`#thinking-pool`](mcp-thinking#thinking-pool): [Thinking and models](mcp-thinking)
- <a name="thinking-requests"></a>[`#thinking-requests`](mcp-thinking#thinking-requests): [Thinking and models](mcp-thinking)
- <a name="what-was-sent-a-messages-context"></a>[`#what-was-sent-a-messages-context`](mcp-thinking#what-was-sent-a-messages-context): [Thinking and models](mcp-thinking)
- <a name="image-and-audio-models"></a>[`#image-and-audio-models`](mcp-thinking#image-and-audio-models): [Thinking and models](mcp-thinking)
- <a name="live-floor-the-live-turn-first"></a>[`#live-floor-the-live-turn-first`](mcp-thinking#live-floor-the-live-turn-first): [Thinking and models](mcp-thinking)
- <a name="searching-past-conversations"></a>[`#searching-past-conversations`](mcp-apps#searching-past-conversations): [Apps, home and memory](mcp-apps)
- <a name="creations"></a>[`#creations`](mcp-apps#creations): [Apps, home and memory](mcp-apps)
- <a name="reading"></a>[`#reading`](mcp-thinking#reading): [Thinking and models](mcp-thinking)
- <a name="picture-making"></a>[`#picture-making`](mcp-thinking#picture-making): [Thinking and models](mcp-thinking)
- <a name="motion"></a>[`#motion`](mcp-characters#motion): [Characters](mcp-characters)
- <a name="body-motions"></a>[`#body-motions`](mcp-characters#body-motions): [Characters](mcp-characters)
- <a name="reminders"></a>[`#reminders`](mcp-apps#reminders): [Apps, home and memory](mcp-apps)
- <a name="check-ins"></a>[`#check-ins`](mcp-apps#check-ins): [Apps, home and memory](mcp-apps)
- <a name="local-mcp-control-windows"></a>[`#local-mcp-control-windows`](mcp-start-here#local-mcp-control-windows): [Start here](mcp-start-here)
- <a name="elevenlabs-voice"></a>[`#elevenlabs-voice`](mcp-voice#elevenlabs-voice): [Voice and listening](mcp-voice)
- <a name="latency"></a>[`#latency`](mcp-diagnostics#latency): [Diagnostics and logs](mcp-diagnostics)
- <a name="martlet-for-linux-and-macos"></a>[`#martlet-for-linux-and-macos`](mcp-diagnostics#martlet-for-linux-and-macos): [Diagnostics and logs](mcp-diagnostics)
- <a name="verifying-changes-with-martlet-mcp"></a>[`#verifying-changes-with-martlet-mcp`](mcp-start-here#verifying-changes-with-martlet-mcp): [Start here](mcp-start-here)
- <a name="extending-the-server"></a>[`#extending-the-server`](mcp-start-here#extending-the-server): [Start here](mcp-start-here)
