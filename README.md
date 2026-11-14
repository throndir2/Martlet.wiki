# Wiki source

**Status:** Implemented
**Last Updated:** 2026-11-13
**Audience:** Developers and coding agents
**Last verified:** 2026-11-13 against b1688a8de
**Code:** `scripts/Publish-Wiki.ps1`

The pages of the [Martlet Wiki](Home). The root README links to them.

1. Edit the pages here. Link to another page by its name, for example `[Vision](Vision)`. Link to a repository file with an absolute `https://github.com/throndir2/Martlet/blob/main/...` address.
2. Check the links with `.\scripts\Publish-Wiki.ps1 -CheckOnly`.
3. After the change merges, publish with `.\scripts\Publish-Wiki.ps1`.

The wiki is generated from these files. A publish replaces edits made on the wiki in the browser. `_Sidebar.md` and `_Footer.md` are navigation fragments, not articles.

## Get started

| Page | Question it answers |
| --- | --- |
| [Home](Home) | Where do I start? |
| [Installing Martlet](Installing-Martlet) | How do I install the Windows app, and what does the installer do? |
| [First Steps](First-Steps) | What does the welcome tour set up? |
| [Linux and Mac](Linux-and-Mac) | What does the Linux and macOS companion do? |
| [FAQ](FAQ) | What are the short answers to common questions? |

## Talk and listen

| Page | Question it answers |
| --- | --- |
| [Talking to Martlet](Talking-to-Martlet) | How do I talk, type and interrupt? |
| [Listening and Voice ID](Listening-and-Voice-ID) | How does she hear me and know who speaks? |
| [Voices](Voices) | How do I pick or clone a voice? |
| [Singing](Singing) | How does she write and sing songs? |

## Her look and mind

| Page | Question it answers |
| --- | --- |
| [The Character](The-Character) | How does the on-screen character work? |
| [Vision](Vision) | How does she watch my screen or camera? |
| [App Guides](App-Guides) | How does she learn the apps and games I use? |
| [Thinking](Thinking) | Which model writes her replies, and how do I set it up? |
| [Personality and Characters](Personality-and-Characters) | How do I change her personality or import a card? |
| [Memory](Memory) | What does she remember, and where is it kept? |

## Extras

| Page | Question it answers |
| --- | --- |
| [Tools and MCP](Tools-and-MCP) | Which tools can she use, and how do I add more? |
| [Pictures and Creations](Pictures-and-Creations) | How does she paint, write songs and research? |
| [Smart Home](Smart-Home) | How do I connect Home Assistant? |
| [Discord](Discord) | How do I use Martlet on Discord? |
| [Telegram](Telegram) | How do I message her from Telegram or WhatsApp? |

## Computers and people

| Page | Question it answers |
| --- | --- |
| [Multiple Computers](Multiple-Computers) | How do my computers work together? |
| [Setting Up a Host](Setting-Up-a-Host) | How do I set up a computer that runs jobs? |
| [Sharing with Friends](Sharing-with-Friends) | How do I share a host or give keys to other apps? |
| [Accounts and Household](Accounts-and-Household) | How do people in a household get their own Martlet? |

## Help

| Page | Question it answers |
| --- | --- |
| [App Settings and Updates](App-Settings-and-Updates) | Where are the settings, and how does updating work? |
| [Privacy and Safety](Privacy-and-Safety) | What data goes where, and what can she do? |
| [Troubleshooting](Troubleshooting) | What do I do when something fails? |

## For developers

| Page | Question it answers |
| --- | --- |
| [Developer Guide](Developer-Guide) | Where do I start as a contributor? |
| [Repository Layout](Repository-Layout) | Which folder holds what? |
| [Source Projects](Source-Projects) | What do the smaller source projects do? |
| [Architecture](Architecture) | How do the app, companion and host fit together? |
| [Validation and Testing](Validation-and-Testing) | How do I validate a change? |
| [Martlet MCP Server](Martlet-MCP-Server) | How do I use Martlet through its own MCP server? |
| [Packaging](Packaging) | How are the installers and packages built? |
| [Releasing](Releasing) | How do I publish a release? |
| [Roadmap](Roadmap) | What is built, and what is planned? |