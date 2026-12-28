# khoibot's commands

## Current Commands

- **!ping**

Test if the bot is up. Will also respond with latency in ms.

- **!help**

Shows a help message. Or does it?

- **!docs**

Sends a link to these docs.

- **!credits**

Shows who gets the credit for some of the commands.

### Games

All the games are explained on the [games page](gms).

- **!decrypt**, **!anagram**, **!numguess**, **!wordle**, **!wordchain**, **!hangman**, **!trivia**, **!math**, **!minesweeper**, **!crossword**

Word, number and puzzle games for the whole group. Most of them take `hint` and `cancel`.

- **!ttt**, **!connect4**, **!chess**

Play another person (they join with `join`) or the bot (with `ai`).

- **!rps**

Rock paper scissors against the bot: `!rps <rock|paper|scissors>`, or just the first letter.

- **!coin**

Flips a coin.

- **!roll**

Takes in two types of inputs: \[sides\] or \[count\]d\[sides\]

It will roll that number of dice with that number of sides.

- **!hotpotato** and **!pass**

Starts a game of [hot potato](gms#hot-potato), and `!pass @user` passes it on. If you don't mention anyone it goes back to whoever passed it to you.

- **!tournament**

Runs a decrypt or math [tournament](gms#tournaments) for the group.

- **!blackjack** and **!slots**

[Casino games](gms#blackjack-and-slots). Add a number to bet points, like `!blackjack 100`.

- **!casino**

[Points, ranks, loans, stocks and savings](gms#casino). `!casino` on its own shows your rank.

### AI

- **!ai**

Chats with the AI. It follows the conversation in the group. Use `!ai imagine <description>` to draw a picture, `!ai story <idea>` for a short story and `!ai setpersonality preset <name>` to change how it talks. `!ai forget` makes it forget the conversation. Reply to a picture with `!ai witt` to ask what's in it, and add `-voice` to get the answer as a voice note.

- **!summarise**

Summarises some text, a message you reply to, or the last few messages in the group. Give it a number to pick how many messages.

- **!drunkify**

Turns your text into slurred drunk talk.

### Stickers, voice and pictures

- **!sticker**

Turns an image into a sticker, or a video or gif into an animated one. Reply to it, or use it as the caption. For a slideshow, use `!sticker add` on 2 to 8 images and then `!sticker done`. (`!animsticker` still works too.)

- **!ts**

Draws text on a sticker: `!ts [font] <text>`, or reply to a message. Run it on its own to see the fonts and the animated styles.

- **!tscss**

Draws text on a sticker with your own css, so it can look however you want. Run it on its own for an example.

- **!edit**

Edits an image or sticker with crop, cut, draw and text. Run it on its own to see the full help.

- **!tts**

Reads text out loud as a voice note: `!tts [accent or language] <text>`, or reply to a message. `!tts listaccents` shows every accent and voice you can pick.

- **!ttssearch**

Searches Fish Audio for voices. Reply with a number to get a voice id, then use it with `!tts <voice id> <text>`.

- **!toimage**, **!togif** and **!tomp3**

Reply to a sticker to turn it into a normal picture, to an animated sticker or short video to turn it into a gif, or to a video or voice note to get the sound as an mp3.

### Maths

- **!calc**

Does maths for you, one sum per line. It knows the usual stuff (+ - * / ^), % and mod for remainders, ! for factorials, brackets, π, √, × and ÷, and functions like sqrt, sin, cos, log and round. Also has the constants pi, e and tau.

- **!func**

For recursion, with exact whole numbers: `!func f(n) = n < 2 ? n : f(n - 1) + f(n - 2); f(20)`. `ack(m, n)` is built in.

- **!plot**

Plots a maths expression and sends the graph.

### Random stuff

- **!joke** and **!fact**

Sends a random joke or fact.

- **!quote**

Quotes some text and mentions you. You can also reply to a message.

- **!roast**

A short, friendly roast. About you if you leave it blank, or use `!roast @user`.

- **!compliment**

A short compliment. Works like !roast.

- **!ship**

Ships two people or things together, like `!ship ship, boat`, and says how compatible they are.

- **!translate**

Translates some text into the language you pick: `!translate <language> <text>`. You can also reply to a message.

- **!cat**, **!dog** and **!meme**

Sends a random cat photo, dog photo or meme.

- **!scp**

Looks up an SCP item by number, like `!scp 123`.

- **!define**

Looks up the definition of a word.

- **!wiki**

Sends a Wikipedia summary.

- **!weather**

Shows the weather for a place. Add `forecast 7` for the next 7 days or `forecast 24` for the next 24 hours.

- **!plane**

Shows plane photos and their name/model.

- **!pfp**

Looks up someone's profile picture from their number.

- **!whoami**

Shows your phone number, your LID and the group ID.

### Custom commands

- **!cmd**

Makes your own commands and keyword replies for the group. It only works if a trusted user turned it on, and everything it can do is on the [custom commands page](custom-commands). `!cmd help` shows how to start.

### Web commands

These only work if the bot owner/hoster turned them on.

- **!song** and **!video**

Sends a song as an mp3 or a video as an mp4. Give it a youtube, instagram or tiktok link, or some words and then reply with a number to pick one. A mod can turn them off with [downloadsenabled](moderation#downloadsenabled).

- **!ytinfo**

Shows the title, channel, length and views of a youtube link.

- **!websearch**, **!news**, **!youtube**, **!reddit**, **!hn**, **!image** and **!gif**

Searches for something and sends the top results.

- **!read**, **!tldr** and **!screenshot**

Reads a web page, summarises it, or sends a screenshot of it.

- **!expand**, **!redirects** and **!archive**

Shows where a short link goes, every hop a link takes, or the closest saved copy on the Wayback Machine.

- **!isup**, **!pinghost**, **!dns**, **!whois** and **!ip**

Network stuff: is a site up, how fast does it answer, its dns records, who registered it, and roughly where an ip is.

- **!github**, **!pokemon**, **!qr** and **!flight**

Shows a GitHub user or repo, a pokemon, makes a qr code, or shows the usual route of a flight number.

## Moderation Commands

These are for group admins and trusted users.

- **!mod**

The main command to manage [moderation-based actions](moderation)

- **!warn**

Gives someone a warning: `!warn <@user|number> <reason>`. Put a number before the reason to give more than one. At the limit the bot does whatever the [warn settings](moderation#warnaction) say.

- **!warnings** and **!modlog**

Lists the warnings and shushes in the group, or one person's. `!warnings` also shows the reason for each one.

- **!unwarn**

Takes a warning off someone. Add `all` to clear them.

- **!ban**

Makes the bot ignore someone in this group, for a set time if you want: `!ban [@user|number] [duration]`.

- **!unban**

As the name implies, it unbanns the person who was previously banned with `!unban [@user|number]`

- **!shush**

Deletes everything someone sends, for a set time if you want: `!shush [duration] <@user|number> <reason>`.

- **!unshush**

Stops deleting their messages.

- **!mute**

Locks the group so only admins can talk, for a set time if you want.

- **!unmute**

Unlocks the group.

- **!automute**

Mutes the group on a schedule: `!automute <once|all> <HH:MM>`, or `!automute off`.

- **!autounmute**

Unmutes the group on a schedule. Works like !automute.

- **!slowmode**

Makes everyone wait between messages: `!slowmode <seconds>`, or `!slowmode off`.

- **!delete**

Deletes the last few messages in the group: `!delete <1-100>`, or reply to one message to delete just that.

- **!deletelog**

Shows the last messages people deleted or edited, with what they said before.

- **!promote** and **!demote**

Makes people group admins or takes it away, up to 10 at a time.

- **!execute**

Kicks someone out of the group: `!execute <@user|number>`.

## Trusted Commands

These ones only work for trusted users.

- **!special**

A bunch of trusted extras. `!special join <group invite link>` and `!special leave <group id>` make the bot join or leave a group, and `!special listgroups` lists every group it is in. `!special addmember <number>` adds a number to the group you run it in, and `!special kickfrom <group id> <number>` removes a number from a group. `!special forceban <add|remove|list> [number]` bans a number from using the bot everywhere, and `!special debug` dumps some debug info (we dont talk about this). There are also casino ones, like `!special casinodefbal`, `!special resetcasinobal`, `!special casinointrestrate` and `!special casinosaverate`.

- **!blacklist**

A blacklisted number gets removed as soon as they join a group the bot is an admin in: `!blacklist <add|remove|list> [number]`.

- **!antiban**

Shows the anti-ban status and lets you change the rate limits. Use `!antiban banrisk` to check the ban risk and `!antiban reset` to reset it.

- **!messagedelay**

Changes how long the bot waits before sending a message: `!messagedelay set <min> <max>`, or `!messagedelay reset`.

- **!messagecooldown**

Changes how long people wait between commands: `!messagecooldown <normal> <heavy>`, or `!messagecooldown <on|off>`.

- **!bot**

Stops or resumes all sending from the bot with `!bot off` and `!bot on`.
