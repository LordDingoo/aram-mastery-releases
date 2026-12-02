<p align="center">
  <img src="docs/icon.png" width="120" alt="ARAM Mastery">
</p>

<h1 align="center">ARAM Mastery</h1>

<p align="center">
  A free companion app for League of Legends, built for ARAM.<br>
  Track your games, see how you play and get every champion to your mastery goal.
</p>

<p align="center">
  <a href="../../releases/latest"><b>Download the latest version</b></a>
</p>

<p align="center">
  <img src="docs/overview.png" width="820" alt="Overview with games, win rate, mastery goal and form">
</p>

## Download

1. Go to **[Releases](../../releases/latest)** and download **`ARAM Mastery Setup X.Y.Z.exe`**.
2. Run it. The app installs for your user only (no administrator needed) and appears in the Start menu.
3. Start League of Legends and open ARAM Mastery.

Prefer not to install? Download the zip file instead, unpack it and run `ARAM Mastery.exe` in the folder.

**Updates.** The app checks this repository and tells you when a new version is out. You install it from inside the app, and your games, achievements and settings are kept.

**Requirements**
- Windows 10 or 11.
- The League of Legends client for live data. Without it the app still shows your saved games, statistics and last known mastery.
- Internet the first time, so images and item data can be downloaded.

**If Windows blocks the installer**
- *"Windows protected your PC"* (SmartScreen) appears because the app is not signed with a paid certificate. Click **More info** and then **Run anyway**.
- Microsoft Defender sometimes flags small Python-based apps by mistake. Every release is scanned with Defender before it is published.

## What it does

**Mastery goal.** Pick a level (for example 10) and see how many champions are there, who is closest and what is left.

**Champions.** Every champion as a card with your most used skin, search and filters. Open one for win rate, KDA, trends, your games with it and a skin gallery.

<p align="center">
  <img src="docs/champions.png" width="820" alt="Champion cards with mastery level and progress">
</p>

**Champ select.** Your options, the bench and your teammates with mastery level, a team analysis (AD/AP, frontline, engage, utility) and which pick takes you closest to the next mastery level.

<p align="center">
  <img src="docs/champ-select.png" width="820" alt="Champ select with team analysis and recommendations">
</p>

**In game.** A live scoreboard with game clock, K/D/A, gold, items and kill feed, plus the records you can beat in the game.

**After the game.** Victory or defeat with your numbers against your own average, mastery points, who carried your team and every player's place from 1 to 10.

<p align="center">
  <img src="docs/post-game.png" width="820" alt="Post-game with grade, mastery points and scoreboard">
</p>

**MVP and SVP.** The app scores all 10 players in your saved games. MVP is the best player on the winning team, SVP the best on the losing team.

**Insights.** Your play style as a radar, a calendar of your games, when during the day you win, your share of the team's kills, damage and gold, and how often you are MVP or SVP.

<p align="center">
  <img src="docs/insights.png" width="820" alt="Insights with play style radar, calendar and MVP statistics">
</p>

**Friends.** Follow your friends and see a race for who has the most champions at your mastery goal, the most points, the best win rate and the most MVP and SVP titles. Add players with one click from your friends list, or look up any Riot ID.

<p align="center">
  <img src="docs/friends.png" width="820" alt="Friends page with a mastery race between you and the players you follow">
</p>

Every player has a profile with a head-to-head against you, your play styles on top of each other and a mastery duel champion by champion.

<p align="center">
  <img src="docs/friend.png" width="820" alt="Player profile with a head-to-head comparison">
</p>

**Matches.** Every saved ARAM game with both teams, damage, items and what happened in champ select.

<p align="center">
  <img src="docs/match.png" width="820" alt="Match view with both teams">
</p>

**Achievements.** 42 ARAM achievements with up to 6 levels each, 225 levels in total, unlocked automatically from your games.

**Random build.** Rolls a random build in champ select and sends it to the in-game shop as an item set.

**Two interfaces.** The new wide interface is the default. The classic narrow one is still there under Settings → Interface, and both use the same data.

**Danish and English.** Switch language under Settings.

## Where the data comes from

- The app reads the League client's local API and Riot's Live Client Data API on your own PC. It shows only what you could already see yourself.
- It does not automate any input, does not read game memory and changes nothing in the client, apart from saving the random build as an item set.
- The client only hands out your most recent games, so the app saves each ARAM game itself. Statistics get better the longer you use it.
- Everything is stored locally in `%LOCALAPPDATA%\ARAM Mastery\`.
- On the Friends page, players without the app are read from the League client: their mastery and latest 20 games.

## Sharing

From version 3.1.0 your profile is shared with other people who use ARAM Mastery, so friends with the app can see each other's whole history, also when League is closed.

- **What is sent:** only your own numbers. Riot ID, profile icon, level, mastery per champion, achievement counts and your saved ARAM games with your own stats. No other players' names are sent.
- **Who can see it:** people who use the app and share their own profile.
- **When it starts:** the app shows a notice the first time. Nothing is sent before that notice has been shown.
- **How to turn it off:** Settings → Sharing. Turning it off deletes your profile on the server.
- **Where it goes:** a small server run by the developer of the app. It is not run by Riot Games.

The screenshots above use made-up demo data.

## Dansk

ARAM Mastery er en gratis companion-app til League of Legends, lavet til ARAM. Hent `ARAM Mastery Setup X.Y.Z.exe` under **[Releases](../../releases/latest)** og kør den. Appen giver selv besked, når der er en ny version, og sproget kan skiftes til dansk under Settings.

## Legal

ARAM Mastery isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.

Champion images and the mastery crest belong to Riot Games. The app is free and may not be sold.
