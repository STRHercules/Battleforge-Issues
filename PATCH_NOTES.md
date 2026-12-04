# Battleforge patch notes

Every Battleforge release, newest first. Downloads are on
[Releases](https://github.com/STRHercules/Battleforge-Issues/releases); found a problem?
[Open a bug report](https://github.com/STRHercules/Battleforge-Issues/issues/new?template=bug_report.yml)
and include your version (shown bottom-left of the main menu).

- [0.1.21](#0121) · December 4, 2026
- [0.1.20](#0120) · not released separately; included in 0.1.21
- [0.1.19](#0119) · December 4, 2026

---

## 0.1.21

*December 4, 2026 · Alpha*

> [!IMPORTANT]
> Everyone needs **0.1.21** to play online together; older versions can't join its matches. This is the last version you have to download by hand: from now
> on Battleforge offers each update itself.

### Automatic updates
- When Battleforge starts, it checks for a newer version. If there is one, an **Update to x.y.z**
  button appears at the top right of the main menu.
- Click it and Battleforge downloads the update, checks it against the published checksum,
  closes, installs over your current copy and starts again. Your Data folder, settings and
  progress are kept.
- If Battleforge is installed in a folder that needs administrator rights, Windows asks for
  permission first.

### A shared carousel
- **Everyone sees everyone.** Every player's Hero now stands at the same carousel, and you can
  watch the other commanders run for their picks.
- **Opening carousel:** a 5-second countdown starts the match. The carousel spins while every
  Hero stays put, so you can scout the champions and items. Click a walker during the countdown
  to have your Hero run for it the moment the gates open. At zero, everyone moves at once and
  the first to reach a champion gets it.
- **Later carousels** still go in turns, lowest health first. You stay in place until it's your
  turn.

### Account recovery
- **Forgot password** on the Welcome screen has two new ways back into your account:
  - **Email me a code:** type your username and Battleforge emails a reset code to the
    address you signed up with. Enter the code and a new password, then click
    **Reset password**. Codes work once and last 24 hours.
  - **Reset with Discord:** if your account is linked to Discord, type a new password twice,
    click **Reset with Discord** and approve the request in Discord. You're signed straight in.

### Camera
- You can zoom in about twice as close to the board.
- Right-clicking to move your Hero no longer twitches the camera. The camera only turns once
  you hold the right mouse button for a moment.

### Good to know
- Email codes and Discord recovery depend on the server having them switched on. If a button
  says the server doesn't support it, ask in the [Discord](https://discord.gg/RsDJZqdWdf).
- Moving from 0.1.19? This release also includes everything from [0.1.20](#0120) below.

---

## 0.1.20

*Built for testing; never published on its own. Everything here ships in 0.1.21.*

### Discord Rich Presence
- Your Discord profile shows that you're playing Battleforge, with the Battleforge crest and how
  long you've been playing.
- It shows what you're doing: in the menus, searching for a match, outfitting your Hero, in the
  world editor, waiting in a lobby (with how many seats are filled) or in a match (Solo or
  Online, the stage, your health and the current phase).

### Invite friends through Discord
- While you're in an open PlanetKai lobby, friends can click **Join** on your Discord profile, or
  you can invite them from any Discord chat with **+ → Invite to Battleforge**.
- If Battleforge is closed, Discord starts it and it joins your lobby.
- Invites only take effect from the main menu; they never pull you out of a match.

### Link your Discord account
- New **Link Discord** button at the top right of the main menu. Sign in, click it and approve
  the request in Discord.
- Battleforge only receives your Discord username and ID, never your email, servers or messages.

---

## 0.1.19

*December 4, 2026 · Alpha · first public release*

### Linking your WoW data is easier
- **Options → Game Data** has a **Browse...** button that opens the Windows folder picker.
- You can paste a path with **Ctrl+V**, including Explorer's *Copy as path* (with quotes).
- The path saves as soon as it's valid, and you can pick either the `Data` folder or the WoW
  folder that contains it.

### Installer fixes
- Fixed the WoW Data folder sometimes not being saved during setup.
- Fixed folders with accented or other non-English characters in their path.
- If a saved Data folder stops working, Battleforge falls back to the one chosen during setup.

### Online play
- Fixed **Browse Lobbies** timing out when playing over the internet.

### General
- No console window opens behind the game anymore.
