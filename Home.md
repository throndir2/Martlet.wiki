# Home

**Status:** Implemented
**Last Updated:** 2026-11-13
**Audience:** Users
**Last verified:** 2026-11-13 against b1688a8de
**Code:** `src/Martlet.Desktop/MainWindow.xaml`, `src/Martlet.Desktop/MainWindow.Home.cs`, `src/Martlet.Desktop/MainWindow.HealthView.cs`, `src/Martlet.Desktop/Pages/Home/GetStarted.cs`

Martlet is an AI companion for your computer. Use the links below to set it up and learn about its features.

## Start here

1. [Install Martlet](Installing-Martlet).
2. Follow [First Steps](First-Steps).
3. [Talk to Martlet](Talking-to-Martlet).

## Using Martlet

| Page | What it covers |
| --- | --- |
| [Installing Martlet](Installing-Martlet) | Download and install the Windows app. |
| [First Steps](First-Steps) | The welcome tour and the first steps on Home. |
| [Linux and Mac](Linux-and-Mac) | The separate Linux and macOS companion app. |
| [Talking to Martlet](Talking-to-Martlet) | Text, voice and the talk window. |
| [Thinking](Thinking) | Local models, model apps and background thinking. |
| [Listening and Voice ID](Listening-and-Voice-ID) | Microphones and speech recognition. |
| [Voices](Voices) | Speech voices. |
| [The Character](The-Character) | Character models and display. |
| [Vision](Vision) | Screen and camera features. |
| [Multiple Computers](Multiple-Computers) | Paired computers and shared work. |
| [Setting Up a Host](Setting-Up-a-Host) | Set up a computer to run host jobs. |
| [App Settings and Updates](App-Settings-and-Updates) | App settings and updates. |
| [Troubleshooting](Troubleshooting) | Fix common problems. |
| [FAQ](FAQ) | Short answers. |

## Home in the app

The app's **Home** page shows setup steps, health checks and items that need attention. Its **Get started** card guides you through three steps:

1. Set up where Martlet runs.
2. Choose who Martlet is.
3. Talk with Martlet.

Home also opens the controls for each step. See [First Steps](First-Steps).

## For developers

Start with the [Developer Guide](Developer-Guide). See [Repository Layout](Repository-Layout), [Architecture](Architecture), [Validation and Testing](Validation-and-Testing), [Martlet MCP Server](Martlet-MCP-Server), [Packaging](Packaging), [Releasing](Releasing) and [Roadmap](Roadmap).

More detail: [README](https://github.com/throndir2/Martlet/blob/main/README.md), [Changelog](https://github.com/throndir2/Martlet/blob/main/CHANGELOG.md), [all documentation](https://github.com/throndir2/Martlet/tree/main/docs).

## Knowledge map

**Status:** Implemented
**Last Updated:** 2026-11-13
**Audience:** Developers and coding agents
**Last verified:** 2026-11-13 against 5f40af2d9 (page map and local Markdown links checked; page bodies are verified separately)
**Code:** Indexed areas include `src/Martlet.Core/`, `src/Martlet.Conversation/`, and `src/Martlet.Desktop/`.

Search this knowledge base with `kb_search`, then read cited sections with
`kb_read_section`. Follow their `Code` lines to the source.
Use [the page contract](kb-knowledge-base) when you update a page.

## Knowledge folders

- [KB maintenance](kb-README): How do agents search and keep these pages true?
- [MCP guides](mcp-README): Which tools reach and show each Martlet feature?
- [Wiki source](README): Which guides help people use and develop Martlet?
- [Images](https://github.com/throndir2/Martlet/tree/main/docs/images): Where do the guides keep screenshots?

## Main code areas

| Code folder | Start page | Question |
| --- | --- | --- |
| `src/Martlet.Core` | [Settings and cluster](CLUSTER) | Which choices travel between computers? |
| `src/Martlet.Conversation` | [Conversation](CONVERSATION) | How does Martlet prepare replies and background work? |
| `src/Martlet.Desktop` | [Desktop](DESKTOP_APP) | How does the Windows app connect its features? |
| `src/Martlet.Companion` | [Companion](DESKTOP_LINUX_MACOS) | What runs on Linux and macOS? |
| `src/Martlet.Mcp`, `src/Martlet.Mcp.Protocol` | [MCP](MCP) | How can an assistant control and inspect Martlet? |
| `src/Martlet.Providers` | [Endpoints](OPENAI_ENDPOINT) | How does Martlet call model providers? |
| `src/Martlet.Memory` | [Memory](docs-Memory) | How does Martlet keep and retrieve memories? |
| `src/Martlet.Audio`, `src/Martlet.EchoCancellation` | [Echo cancellation](ECHO_CANCELLATION) | How does Martlet remove speaker sound from microphone audio? |
| `src/Martlet.Avatar*`, `src/Martlet.Rendering*` | [Avatars](AVATARS) | How does the character render and move? |
| `workers`, `deploy/host` | [Cluster](CLUSTER) | How do worker roles run on a host? |
| `scripts`, `tests` | [Validation](VALIDATION) | How do developers check a change locally? |
| `packaging` | [Installation](INSTALLATION_SUPPORT) | How do packages deliver Martlet? |

The code-area names above are navigation hints, not `Code` coverage.
Use the exact paths on each area page. The [decision map](DECISION_MAP)
identifies the owner of a rule. The [glossary](GLOSSARY) defines its terms.

## Pages

- [Accounts](ACCOUNTS): How do accounts and household choices work?
- [Android](ANDROID): What is implemented or planned for Android?
- [API](API): Which API contracts does Martlet expose?
- [App guides](APP_GUIDES): How does Martlet guide work in another app?
- [Architecture](docs-Architecture): How do the main systems fit together?
- [Audio](AUDIO): How do audio capture and playback work?
- [Audio notices](AUDIO_NOTICES): Which rights apply to audio dependencies?
- [Avatars](AVATARS): How does the character render?
- [Capture](CAPTURE): How does capture stay bounded and consented?
- [Chatterbox voice](CHATTERBOX_VOICE): How does the Chatterbox worker speak?
- [Cleanup](CLEANUP): How do developers remove their build output?
- [Cluster](CLUSTER): How do computers share roles and settings?
- [Companion requirements](COMPANION_REQUIREMENTS): What must a companion provide?
- [Components](COMPONENTS): Which component design note was replaced?
- [Conversation](CONVERSATION): How do replies and background jobs run?
- [Creations](CREATIONS): How does Martlet create and track output?
- [Decision map](DECISION_MAP): Which source owns each important decision?
- [Deep research](DEEP_RESEARCH): How does research work run?
- [Echo cancellation](ECHO_CANCELLATION): How does Martlet remove speaker sound from microphone audio?
- [Desktop app](DESKTOP_APP): What does the Windows desktop implement?
- [Linux and macOS desktop](DESKTOP_LINUX_MACOS): What works on the cross-platform desktop?
- [Diagnostics](DIAGNOSTICS): How does Doctor diagnose setup and local component problems?
- [Dia voice](DIA_VOICE): How does the Dia worker speak?
- [Discord](docs-Discord): How does Martlet connect to Discord?
- [ElevenLabs voice](ELEVENLABS_VOICE): How does the ElevenLabs voice adapter work?
- [F5 voice](F5_VOICE): How does the F5 worker speak?
- [Game state plan](GAME_STATE_PLAN): Which completed plan was replaced by current game-state guides?
- [Glossary](GLOSSARY): Which names describe Martlet concepts?
- [GPT-SoVITS voice](GPT_SOVITS_VOICE): How does the GPT-SoVITS worker speak?
- [Hosted Thinking](HOSTED_THINKING): How does Thinking use a hosted model?
- [Installation and support](INSTALLATION_SUPPORT): How does setup deliver and recover components?
- [iOS](IOS): What is implemented or planned for iOS?
- [Local model apps](LOCAL_MODEL_APPS): How does Martlet find local model servers?
- [Lorebooks](LOREBOOKS): How does conversation use lorebook entries?
- [macOS](MACOS): Which macOS constraints and plans apply?
- [MCP](MCP): Which MCP guide covers a feature?
- [Memory](docs-Memory): How are memories stored and retrieved?
- [Messaging](MESSAGING): How does messaging connect to conversation?
- [Model catalog](MODEL_CATALOG): How is model metadata refreshed and used?
- [Motion host](MOTION_HOST): How does the motion worker run?
- [Network](NETWORK): How do paired computers communicate?
- [OCR host](OCR_HOST): How does the OCR role read screen images on a host?
- [OpenAI endpoint](OPENAI_ENDPOINT): How do compatible endpoints stream replies?
- [Perception](PERCEPTION): How does perception interpret input?
- [Pictures](PICTURES): How does Martlet work with pictures?
- [Pictures host](PICTURES_HOST): How does a picture worker run?
- [Platforms](PLATFORMS): Which platform supports each capability?
- [Prerequisites](PREREQUISITES): What is bundled, installed, or supplied by the user?
- [Reading](READING): How does OCR read the screen and which computers can run it?
- [Recommendation design](RECOMMENDATION_DESIGN): Which recommendation design was replaced?
- [Recommended setups](RECOMMENDED_SETUPS): How does Martlet choose a setup?
- [Research ledger](RESEARCH): Which historical sources informed earlier design work?
- [Resource footprints](RESOURCE_FOOTPRINTS): How are resource measurements recorded?
- [Screen commentary](SCREEN_COMMENTARY): How does Martlet comment on a screen?
- [Search](SEARCH): How does search retrieve information?
- [Sense models](SENSE_MODELS): Which model takes a picture or recording?
- [Setup](SETUP): How do setup operations and credentials work?
- [Singing](docs-Singing): How does Martlet sing?
- [Smart home](SMART_HOME): How does Martlet use Home Assistant?
- [Troubleshooting](docs-Troubleshooting): How do users inspect and recover problems?
- [UI design](UI_DESIGN): Which interface rules and current patterns apply?
- [User stories](USER_STORIES): Which user flows does Martlet target?
- [VAD](VAD): How does voice activity detection find speech?
- [Validation](VALIDATION): How do developers run targeted local checks?
- [Voices](docs-Voices): How do users select and test a voice route?
- [Voice latency](VOICE_LATENCY): What did the 2026-10-03 latency run measure?
- [Voice recognition host](VOICE_RECOGNITION_HOST): How does a host identify a voice?
- [Voice studio](VOICE_STUDIO): Which voice setup design did the current voice controls replace?
- [Welcome wizard](WELCOME_WIZARD): How does first-run setup work?
- [XTTS voice](XTTS_VOICE): How does the XTTS worker speak?

## Mirrored pages

- [Accounts and households](ACCOUNTS)
- [Accounts and Household](Accounts-and-Household)
- [Android phones and tablets: what it takes, and the plan](ANDROID)
- [Martlet's API for other apps and scripts](API)
- [App Guides](App-Guides)
- [App Settings and Updates](App-Settings-and-Updates)
- [App guides: game and app knowledge from the web](APP_GUIDES)
- [Architecture](Architecture)
- [Bounded PCM playback](AUDIO)
- [Audio dependency inventory and notices](AUDIO_NOTICES)
- [Avatar guide: Live2D, VRM and speech animation](AVATARS)
- [V01a explicit microphone capture](CAPTURE)
- [Chatterbox voice engines](CHATTERBOX_VOICE)
- [Cleaning up disk space](CLEANUP)
- [One Martlet on all your computers](CLUSTER)
- [Companion controls and behavior requirements](COMPANION_REQUIREMENTS)
- [Components, jobs and placement (design)](COMPONENTS)
- [Live conversation](CONVERSATION)
- [Creations](CREATIONS)
- [Decision map: which file owns each decision](DECISION_MAP)
- [Deep research: web search and long research jobs](DEEP_RESEARCH)
- [The desktop app: updates, notification area, exiting and appearance](DESKTOP_APP)
- [Linux and macOS desktop companion: research, decision and plan](DESKTOP_LINUX_MACOS)
- [Developer Guide](Developer-Guide)
- [Dia voice engine](DIA_VOICE)
- [Diagnostics](DIAGNOSTICS)
- [Discord](Discord)
- [Architecture and provider contracts](docs-Architecture)
- [Discord](docs-Discord)
- [Memory (P03a/P03b/P03c)](docs-Memory)
- [Singing](docs-Singing)
- [Desktop troubleshooting and local support](docs-Troubleshooting)
- [Recognizing people by voice, and Parakeet](docs-Voices)
- [Echo cancellation](ECHO_CANCELLATION)
- [ElevenLabs voice: your cloned voice with tones](ELEVENLABS_VOICE)
- [F5 worker and reference-voice foundation](F5_VOICE)
- [FAQ](FAQ)
- [First Steps](First-Steps)
- [Game state plan: implementation history](GAME_STATE_PLAN)
- [Glossary: one name for each concept](GLOSSARY)
- [GPT-SoVITS voice](GPT_SOVITS_VOICE)
- [Hosted Thinking: cloud models when Thinking can't run on this PC](HOSTED_THINKING)
- [Installation and support](INSTALLATION_SUPPORT)
- [Installing Martlet](Installing-Martlet)
- [iOS and iPadOS: what it takes, and the plan](IOS)
- [Repository instructions for coding agents](kb-engineering-rules)
- [Repository knowledge base](kb-knowledge-base)
- [Knowledge base maintenance](kb-README)
- [GitHub Wiki mirror](kb-wiki-mirror)
- [Linux and Mac](Linux-and-Mac)
- [Listening and Voice ID](Listening-and-Voice-ID)
- [Local model apps](LOCAL_MODEL_APPS)
- [Lorebooks](LOREBOOKS)
- [macOS: what it takes, and the plan](MACOS)
- [Martlet MCP Server](Martlet-MCP-Server)
- [MCP in Martlet](MCP)
- [MCP: The app's window](mcp-app-window)
- [MCP: Apps, home and memory](mcp-apps)
- [MCP: Characters](mcp-characters)
- [MCP: Diagnostics and logs](mcp-diagnostics)
- [MCP: Computers, network and accounts](mcp-network)
- [MCP: Other](mcp-other)
- [MCP: Tool permissions](mcp-permissions)
- [MCP pages](mcp-README)
- [MCP: Server and protocol internals](mcp-server-protocol)
- [MCP: Settings](mcp-settings)
- [MCP: Start here](mcp-start-here)
- [MCP: Thinking and models](mcp-thinking)
- [MCP: Voice and listening](mcp-voice)
- [Memory](Memory)
- [Messaging apps](MESSAGING)
- [Model catalog: sources, conflicts and design](MODEL_CATALOG)
- [Motion host role](MOTION_HOST)
- [Multiple Computers](Multiple-Computers)
- [Your Martlet network](NETWORK)
- [OCR host role](OCR_HOST)
- [Share your language models: the OpenAI-compatible endpoint](OPENAI_ENDPOINT)
- [Packaging](Packaging)
- [Perception worker contracts](PERCEPTION)
- [Personality and Characters](Personality-and-Characters)
- [Picture making](PICTURES)
- [Pictures and Creations](Pictures-and-Creations)
- [Picture making host role](PICTURES_HOST)
- [Platforms: what each device can do](PLATFORMS)
- [Prerequisites: what Martlet bundles, installs for you, or needs from you](PREREQUISITES)
- [Privacy and Safety](Privacy-and-Safety)
- [Reading the text on your screen](READING)
- [Wiki source](README)
- [Recommendation design: ask three questions, plan for three situations](RECOMMENDATION_DESIGN)
- [Recommended setups: one machine to unlimited budget](RECOMMENDED_SETUPS)
- [Releasing](Releasing)
- [Repository Layout](Repository-Layout)
- [Research and provenance ledger](RESEARCH)
- [Resource footprints](RESOURCE_FOOTPRINTS)
- [Roadmap](Roadmap)
- [Watch my screen: screen-aware commentary](SCREEN_COMMENTARY)
- [Search engine](SEARCH)
- [Image and audio models: who sees, who hears, who answers](SENSE_MODELS)
- [Setting Up a Host](Setting-Up-a-Host)
- [Setup, Windows credentials and local audio](SETUP)
- [Sharing with Friends](Sharing-with-Friends)
- [Singing](Singing)
- [Smart Home](Smart-Home)
- [Smart home and cameras](SMART_HOME)
- [Source Projects](Source-Projects)
- [Talking to Martlet](Talking-to-Martlet)
- [Telegram and WhatsApp](Telegram)
- [The Character](The-Character)
- [Thinking](Thinking)
- [Tools and MCP](Tools-and-MCP)
- [Troubleshooting](Troubleshooting)
- [Martlet desktop UI design](UI_DESIGN)
- [User stories and target flows](USER_STORIES)
- [Voice activity detection](VAD)
- [Validating changes](VALIDATION)
- [Validation and Testing](Validation-and-Testing)
- [Vision](Vision)
- [Voice latency: from you stopping talking to Martlet's voice](VOICE_LATENCY)
- [Voice recognition host role](VOICE_RECOGNITION_HOST)
- [Multi-engine voice setup and comparison](VOICE_STUDIO)
- [Voices](Voices)
- [The welcome wizard](WELCOME_WIZARD)
- [XTTS-v2 voice engine](XTTS_VOICE)
