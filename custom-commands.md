# khoibot's Custom Commands

Everything `!cmd` can do. With custom commands on, anyone in a group can make their own commands and keyword replies in a small language that looks like Python. `!cmd help` has a shorter version of this in the chat, `!cmd help <topic>` goes into triggers, scripts, packs or functions, and `!cmd help <function>` explains just that one, like `!cmd help send_poll`.

## Turning it on

It's off to begin with. A trusted user turns it on for the whole bot with `!special customcommands true`, and `false` or `toggle` turns it off again. After that `!mod customcommandsenabled false` turns it off for the whole community, or for just that group if it isn't in one or doesn't share its settings. To turn it off in only one group of a community, send `!mod local customcommandsenabled` there first. That setting only shows up in `!mod` while custom commands are on for the bot. When they're off, `!cmd` and everything made with it is ignored, but nothing gets deleted.

## Making a command

The script goes on the lines under `!cmd add`. Copy this, send it and `!greet` works:

```
!cmd add greet
cmd greet:
    reply(f"hi {caller}")
```

The first `greet` is the name of the script, and `cmd greet:` is what makes `!greet`. They don't have to be the same. Names can be letters, numbers and `_`, up to 20 of them, and they can't be the name of one of the bot's own commands. 2 spaces, 4 spaces or a tab all work for the indents, as long as the lines in a block line up. If you get the format wrong the bot shows you the right one with an example.

- `!cmd add <name> [-community]` saves a script. Anyone in the group can do it, and the bot reacts with a tick when it worked.
- `!cmd edit <name>` swaps in a new script. Send the whole thing again, not just the line you changed.
- `!cmd del <name>` deletes one.
- `!cmd clear` deletes every script in the group at once, including the ones shared with the community, which are then gone from its other groups too. Only group admins and trusted users can do it, and the bot asks for a yes first. Whatever the scripts saved, like points, stays.
- `!cmd list` shows every script in the group, and `!cmd source <name>` shows what's in one.
- `!cmd test <name> [message]` shows what a script would do without sending or saving anything, like `!cmd test greet !greet bob`. You can also put a script under `!cmd test` to try it before adding it. Scripts that break while they're running don't say anything in the chat, so this is how you find out what went wrong.
- `!cmd docs` sends the link to this page.
- `!cmd dms <on|off>` picks whether scripts in that group can message you privately.

## Triggers

A script can have up to 10 blocks, each one starts with a trigger, and they can all use the functions and values written above them.

| Trigger | When it goes off |
|---|---|
| `cmd hi:` | someone sends `!hi` |
| `on "hello":` | someone says that word |
| `on join:` | someone joins, and `caller` is that person |
| `on leave:` | someone leaves, and `caller` is that person |
| `on vote:` | someone votes in a poll a script sent. `text` is what they picked and `quoted` is the poll |
| `on mention:` | someone tags the bot |
| `on_event "party":` | a script does `emit("party")` |
| `every "2h":` | over and over, counting from when the script was saved |
| `at "21:00":` | once a day |

```
!cmd add greetings
on "a":
    reply("b")

cmd greet:
    count = get_user("greets", 0) + 1
    set_user("greets", count)
    reply(f"hi {caller}, that's {count} times")
```

A keyword has to be the whole word, but capitals don't matter. Keywords with 3 or more letters also catch accents, look-alike letters and spaced out words, so `on "hello":` goes off for `ĥéllö`, `h3llo` and `h e l l o` too.

```
!cmd add hello
on join:
    reply(f"welcome {mention(caller)}!")

on vote:
    if text == "yes":
        emit("time for lunch", name(caller))

on_event "time for lunch":
    reply(f"{text} wants pizza for lunch")
```

`emit(event, text)` sets off every `on_event` with that name, in any script in the group. At most 3 of them can go off from one message, so scripts can't keep setting each other off forever. `react` and `run` don't work in join, leave and vote blocks, since those don't have a message. If a lot of people join at once, only the first 3 get one.

```
!cmd add reminders
every "2h":
    reply("drink some water")

at "21:00":
    if not is_weekend():
        reply("go to bed")
```

`every` can be anything from 30 minutes to 30 days. A group can have 5 schedules, and anything that was meant to go off while the bot was down is skipped. There's no `caller` in a schedule, and `react` and `run` don't work in one. They only work in scripts for one group, not `-community` ones. Times follow `EXTRA_TIMEZONE` (Asia/Singapore by default).

## Who can use what

`!cmd access <name> <everyone|admins|tag <tag>>` picks who can set a script off, like `!cmd access greetings admins` or `!cmd access greetings tag Knight`. `!cmd access <name>` on its own says who it works for now. Only group admins and trusted users can change it, and only they can edit or delete a script that isn't for everyone. Anyone else who tries to use it gets ignored. Any script can hand out tags though, so a tag is more for fun than for keeping people out.

## Sharing with -community

Put `-community` at the very end of `!cmd add`, `!cmd import` or `!cmd pack add` to share a script with every group in the community:

```
!cmd add rules -community
cmd rules:
    reply("*Group rules*
1. be nice
2. no spammy")
```

It doesn't work in groups with `communitywide` off, and scripts with schedules can't be shared this way. A group can have 30 scripts, and a community can have another 30.

## Export and import

`!cmd export <name>` gives you a message to paste into another group. It's already a whole `!cmd import <token>`, so you just send it there. Put a new name after the token if you want the script called something else, like `!cmd import <token> hello`, and `-community` after that to share it. A new name only changes what the script is called, so `!greet` stays `!greet`.

## Packs

A pack is a bunch of commands in one go. `!cmd bundle` is the same thing as `!cmd pack`, so use whichever you like.

- `!cmd packs` lists the ones the bot comes with.
- `!cmd pack add <name or token>` adds everything in a pack. If the group already has a command with the same name, the bot keeps yours, skips that one and tells you which.
- `!cmd pack remove <name>` removes the pack, from the whole community too if it was shared there.
- `!cmd pack make <name> <command> [more commands]` puts a bunch of your own commands in one token, like `!cmd pack make fun greet cookie`. You get a message to paste into another group. Only commands you saved yourself can go in.

Only group admins and trusted users can add and remove packs. `!cmd list` shows which commands came from one.

### The examples pack

`!cmd pack add examples` adds one short command for each of the things people ask about the most. They all start with `ex_`, so they don't get in the way of yours. Use `!cmd source ex_poll` to see how one is made and `!cmd test ex_poll` to try it without sending anything. They count towards the 30 scripts a group can have, so take them out with `!cmd pack remove examples` when you're done.

- Basics: `ex_reply`, `ex_react`, `ex_edit`, `ex_dm`, `ex_multiline`, `ex_args`, `ex_tags`
- Triggers: `ex_on`, `ex_access`
- Group: `ex_poll`, `ex_pin`, `ex_stats`, `ex_schedule`, `ex_reminder`
- Games: `ex_ship`, `ex_rps`, `ex_cards`, `ex_dice`, `ex_economy`
- Media: `ex_ai`, `ex_random_fact`, `ex_sticker`, `ex_meme`, `ex_ascii_art`, `ex_voice_note`

`ex_schedule` sends one message every 30 days, and nothing else in the pack talks unless someone sets it off.

## How scripts look

Most of the basic Python things work: `def`, `return`, `if`, `elif`, `else`, `for`, `while`, `break`, `continue`, `pass`, `del`, `try`, `except`, `and`, `or`, `not`, `in`, `is`, lists, dicts, slices like `text[0:5]` and f-strings (`{x:.2f}` and `{x:,}` too). `import`, `class` and `lambda` don't. The bot reads the scripts itself in `script.js`, so they can't do anything that isn't listed here.

These are there in every script:

| Name | What it is |
|---|---|
| `caller` | whoever set it off |
| `target` | who they mentioned or replied to, or `None` |
| `text` | what they wrote after the command, or the whole message for a keyword |
| `args` | the same thing as a list of words |
| `message` | the message that set it off |
| `quoted` | the message they replied to, or `None` |

Text in quotes can go over several lines, and it's sent just how you typed it. Triple quotes like `"""this"""` work too, if the text has quotes in it.

Some things also work with a dot, like `text.upper()`:

- Text: `.upper()`, `.lower()`, `.title()`, `.capitalize()`, `.strip(chars)`, `.split(separator)`, `.replace(old, new)`, `.startswith(start)`, `.endswith(end)`, `.count(value)`, `.lstrip(chars)`, `.rstrip(chars)`, `.join(list)`, `.find(value)`, `.isdigit()`, `.isalpha()`, `.isalnum()`
- Lists: `.append(value)`, `.remove(value)`, `.count(value)`, `.pop(position)`, `.insert(position, value)`, `.extend(list)`, `.index(value)`, `.sort(key, backwards)`, `.reverse()`, `.clear()`, `.copy()`
- Dicts: `.keys()`, `.values()`, `.items()`, `.get(key, default)`, `.pop(key, default)`, `.update(dict)`, `.clear()`, `.copy()`

On a list, `.sort()` and `.reverse()` change the list itself, while `sort(list)`, `shuffle(list)` and `reverse(list)` give you a new one and leave the old one alone. The key for `sort` can be a function, a dict key or a position.

## Functions

Anything about a person uses the caller unless you put someone else in. Inputs at the end can usually be left out.

### Messages

| Function | What it does | Example |
|---|---|---|
| `reply(text)` | answers the message | `reply("hi")` |
| `reply_to(msg, text)` | answers a certain message | `reply_to(message, "nice")` |
| `react(emoji)` | reacts to the message | `react("🔥")` |
| `edit_own(msg, text)` | changes a message a script sent | `edit_own(reply("wait"), "done")` |
| `delete_own(msg)` | deletes a message a script sent | `delete_own(reply("oops"))` |
| `pin(msg)` | pins a message for a week, the bot has to be an admin | `pin(message)` |
| `send_poll(question, options)` | sends a poll with 2 to 12 options | `send_poll("Lunch?", ["rice", "noodles"])` |
| `poll_results(poll)` | how many votes each option has, as a dict | `poll_results(send_poll("Lunch?", ["rice", "noodles"]))` |
| `quote_text()` | what the message they replied to says | `reply(quote_text() or "nothing")` |
| `quoted_sender()` | who sent the message they replied to | `reply(quoted_sender())` |
| `has_media()` | True if there's a picture, video, sticker, voice note or file | `reply(has_media())` |
| `media_type()` | image, video, gif, sticker, voice, audio or file | `reply(media_type())` |
| `run(command)` | runs one of the bot's own commands | `run("!coin")` |

`reply` gives you back the message it sent, which you can keep with `set_group` and use later in `edit_own` and `delete_own`. Those two only work on messages that scripts sent. Save a poll the same way if you want the votes later, like `set_group("lunch", send_poll("Lunch?", ["rice", "noodles"]))`.

`run` works as the person who set the script off, with all the normal checks and cooldowns, so usually only the first one goes through unless they're trusted. Whoever last saved the script has to be allowed to use that command too, otherwise anyone could write `on "hi": run("!trust ...")` and wait for a trusted user to say hi. It also won't gamble or give away points for anyone except the person who saved the script. When it isn't allowed, nothing happens and `run` gives back `False`.

### People

| Function | What it does | Example |
|---|---|---|
| `name(user)` | their name | `reply(name(caller))` |
| `mention(user)` | tags them | `reply(f"hey {mention(caller)}")` |
| `is_admin(user)` | True if they're a group admin | `reply(is_admin(caller))` |
| `is_trusted(user)` | True if the bot trusts them | `reply(is_trusted(caller))` |
| `msg_count(user)` | how many messages they've sent here | `reply(msg_count(caller))` |
| `last_seen(user)` | when they last said something, or None | `reply(format_time(last_seen(caller) or now()))` |
| `joined_at(user)` | when they joined, or None if the bot missed it | `reply(format_time(joined_at(caller) or now()))` |
| `members()` | everyone in the group | `reply(len(members()))` |
| `member_count()` | how many people are in the group | `reply(member_count())` |
| `random_member()` | someone random from the group | `reply(f"{random_member()} is it")` |
| `top_chatters(n)` | who talks the most, with their message counts | `reply(top_chatters(3))` |
| `online_guess()` | whoever said something in the last 10 minutes | `reply(online_guess())` |
| `group_name()` | what the group is called | `reply(group_name())` |
| `group_id()` | the group's id, for send_to | `reply(group_id())` |

### Tags

| Function | What it does | Example |
|---|---|---|
| `add_tag(user, tag)` | gives someone a tag | `add_tag(caller, "A")` |
| `remove_tag(user, tag)` | takes a tag away | `remove_tag(caller, "A")` |
| `has_tag(user, tag)` | True if they have it | `reply(has_tag(caller, "A"))` |
| `tags(user)` | all of their tags | `reply(tags(caller))` |
| `tagged(tag)` | everyone with that tag | `reply(tagged("A"))` |

Tags are only labels for the group, so they never make anyone an admin or trusted.

### Saving

| Function | What it does | Example |
|---|---|---|
| `get_user(key, default, user)` | something you saved for a person | `reply(get_user("cookies", 0))` |
| `set_user(key, value, user)` | saves something for a person | `set_user("wins", 5)` |
| `delete_user(key, user)` | forgets it again | `delete_user("points")` |
| `get_group(key, default)` | something you saved for the group | `reply(get_group("topic", "none"))` |
| `set_group(key, value)` | saves something for the group | `set_group("topic", "food")` |
| `delete_group(key)` | forgets it again | `delete_group("topic")` |
| `get_community(key, default)` | something you saved for the whole community | `reply(get_community("wins", 0))` |
| `set_community(key, value)` | saves something for the whole community | `set_community("wins", 1)` |
| `delete_community(key)` | forgets it again | `delete_community("wins")` |

Every script in a group can read what the others saved. You can save text, numbers, lists, dicts and messages the bot sent.

### Asking

| Function | What it does | Example |
|---|---|---|
| `ask(user, question, time)` | waits for the next thing they say, or None | `reply(ask(caller, "What's your name?"))` |
| `confirm(question, user, time)` | True if they say yes | `reply(confirm("Really?"))` |
| `menu(options, question, user, time)` | the option they pick, or None | `reply(menu(["tea", "coffee"], "Which one?"))` |
| `wait(time)` | waits up to 60 seconds | `wait("5s")` |

```
!cmd add guess
cmd guess:
    secret = randint(1, 10)
    answer = ask(caller, "Pick a number from 1 to 10")
    if answer is None:
        return
    if to_number(answer, 0) == secret:
        give_money(50)
        reply(f"Yes! You have {money()} coins now")
    else:
        reply(f"Nope, it was {secret}")
```

They wait 60 seconds, or less if you put a time at the end like `ask(caller, "Quick!", 10)`. If nobody answers the bot doesn't say anything, and you get `None` (`False` from `confirm`). For `menu` people can answer with the number or the name.

Everything the script did before it waits is already sent and saved, even if it breaks later. If the bot restarts, or someone edits the script or turns custom commands off, the waiting script just stops.

### Sending

| Function | What it does | Example |
|---|---|---|
| `remind(user, time, text)` | tags them later, from 30 minutes to 30 days | `remind(caller, "2h", "take the food out")` |
| `dm(user, text)` | messages them privately if they sent !cmd dms on | `dm(caller, "psst")` |
| `send_to(group, text)` | posts in another group with custom commands on | `send_to("1234567890@g.us", "hello from here")` |
| `emit(event, text)` | sets off every on_event with that name | `emit("party", "tonight")` |

- A group can have 5 reminders waiting. One is skipped if the bot is down at the time, and deleting the script cancels its reminders.
- `dm` only works on people who sent `!cmd dms on` in that group. `!cmd dms off` stops it, and sending that to the bot privately stops it for every group. The message says which group it came from, and each person gets one a minute at most.
- `send_to` needs custom commands on in the other group too, and whoever last saved the script has to be in it. Send `reply(group_id())` from a script there to get its id. Each group gets one a minute at most, and nobody can be tagged in it.
- `dm` and `send_to` give you `False` when they aren't allowed.

### Media

| Function | What it does | Example |
|---|---|---|
| `ai(prompt)` | a short answer from the AI, or None | `reply(ai("write a haiku") or "not now")` |
| `random_fact()` | a random fact, or None | `reply(random_fact() or "not now")` |
| `tts(text, voice)` | sends a voice note, !tts listaccents has the voices | `tts("hello there", "uk")` |
| `sticker(source)` | makes a sticker from a message or a link | `sticker(quoted)` |
| `meme(source, top, bottom)` | puts text on a picture | `meme(quoted, "top text", "bottom text")` |

- `ai` asks the desktop first and the Pi if the desktop is off, the same as `!ai`. It works once each time a script goes off and once a minute in each group, and you get `None` if it's too soon, the AI is off in the group or it didn't answer. It can take a while, so anything before it is sent and saved first.
- `random_fact` works the same way `!fact` does, so it gives `None` if the extra commands are off, it can't get one, or someone here got one in the last 10 seconds.
- `tts` picks a voice itself if you leave it out. It always uses the voices on the bot's own machine, so Fish Audio voices and the Google one don't work here.
- The source for `sticker` and `meme` can be a message with a picture in it, like `quoted`, or a link. `sticker()` on its own uses the message someone replied to.
- Pictures from links only work with `ENABLE_WEB=1` and `BADWORD_VISION=1`, since they have to get through the picture filter first. If the filter is off or down, nothing gets sent. Pictures from the chat go through it too when it's on.
- A group gets one voice note or picture every 10 seconds.

### Money

| Function | What it does | Example |
|---|---|---|
| `money(user, currency)` | how much they have | `reply(money())` |
| `give_money(amount, user, currency)` | gives them some | `give_money(50)` |
| `take_money(amount, user, currency)` | takes some, False if they don't have enough | `reply(take_money(10))` |
| `pay(user, amount, currency)` | moves money from the caller to someone else | `reply(pay(target, 10))` |
| `top_money(n, currency)` | who has the most | `reply(top_money(3))` |
| `inventory(user)` | a dict of what they have | `reply(inventory())` |
| `item_count(item, user)` | how many of something they have | `reply(item_count("sword"))` |
| `give_item(item, user, amount)` | gives them an item | `give_item("sword")` |
| `take_item(item, user, amount)` | takes an item, False if they don't have it | `reply(take_item("sword"))` |
| `shop(items, currency)` | turns a dict of prices into a list you can send | `reply(shop({"sword": 50, "apple": 5}))` |
| `buy(items, item, currency, amount)` | takes the money and gives the item, False if they can't afford it | `reply(buy({"apple": 5}, "apple"))` |
| `trade(user, give, want, currency)` | asks the other person, then swaps | `reply(trade(target, "sword", 50))` |

```
!cmd add market
items = {"sword": 50, "apple": 5}

cmd market:
    reply(shop(items))

cmd get:
    if buy(items, text):
        reply(f"Here's your {text}, you have {money()} coins left")
    else:
        reply("You can't get that")

cmd work:
    if daily("work"):
        give_money(20)
        give_xp(10)
        reply(f"You got 20 coins, that's {streak('work')} days in a row")
    else:
        reply("You already worked today")
```

Money, items, levels and games are kept for each group, and every script in the group shares them. None of it has anything to do with the casino, so scripts can't see or change anyone's real points. The currency is `coins` unless you put another name, and any name makes a new one. `buy` gives `None` if the shop doesn't have the item. In a `trade` each side can be an item, a dict of items or an amount of money, and it only goes through if they say yes and both still have everything.

### Levels

| Function | What it does | Example |
|---|---|---|
| `xp(user)` | how much xp they have | `reply(xp())` |
| `give_xp(amount, user)` | gives xp, True when they level up | `reply(give_xp(100))` |
| `level(user)` | their level | `reply(level())` |
| `xp_left(user)` | how much xp until the next level | `reply(xp_left())` |
| `top_xp(n)` | who has the most xp | `reply(top_xp(3))` |
| `badges(user)` | all of their badges | `reply(badges())` |
| `give_badge(badge, user)` | gives them a badge | `give_badge("early bird")` |
| `take_badge(badge, user)` | takes a badge away | `take_badge("early bird")` |
| `daily(name, user)` | True the first time each day, then False | `reply(daily("work"))` |
| `streak(name, user)` | how many days in a row they did a daily | `reply(streak("work"))` |

Level 1 takes 100 xp, level 2 another 200, level 3 another 300 and so on. A new day for `daily` starts at midnight in `EXTRA_TIMEZONE`.

### Games

| Function | What it does | Example |
|---|---|---|
| `draw(n, deck)` | takes a card, or a list of n cards | `reply(draw())` |
| `new_deck(deck)` | shuffles a full deck | `new_deck()` |
| `cards_left(deck)` | how many cards are left | `reply(cards_left())` |
| `card_value(card)` | what a card is worth in blackjack | `reply(card_value("K♠"))` |
| `join_lobby(game, user)` | puts them in a lobby, False if they're already in | `reply(join_lobby("race"))` |
| `leave_lobby(game, user)` | takes them out, False if they weren't in | `reply(leave_lobby("race"))` |
| `lobby(game)` | everyone in the lobby | `reply(lobby("race"))` |
| `clear_lobby(game)` | empties the lobby | `clear_lobby("race")` |
| `start_turns(game, people)` | starts taking turns and gives you who's first | `reply(start_turns("race", [caller, target]))` |
| `turn(game)` | whose turn it is | `reply(turn("race"))` |
| `next_turn(game)` | moves on to the next person | `reply(next_turn("race"))` |
| `leave_turns(game, user)` | takes someone out of the turns | `reply(leave_turns("race"))` |
| `end_turns(game)` | stops taking turns | `end_turns("race")` |
| `start_timer(name, time)` | starts a timer, up to a day | `start_timer("race", "30s")` |
| `time_left(name)` | seconds left, 0 when it's over, None if there isn't one | `reply(time_left("race"))` |
| `stop_timer(name)` | forgets the timer | `stop_timer("race")` |

Give a deck a name to keep it apart from the others, like `draw(1, "poker")`. An ace is worth 11. 20 people fit in a lobby. Nothing happens by itself when a timer runs out, so check it when someone plays.

### Fun

| Function | What it does | Example |
|---|---|---|
| `dice(sides, n)` | throws a dice, or a list of n dice | `reply(dice(6, 2))` |
| `roll(text)` | rolls dice and adds them up | `reply(roll("2d6+1"))` |
| `coinflip()` | heads or tails | `reply(coinflip())` |
| `eightball(question)` | a magic 8 ball answer | `reply(eightball("will it rain?"))` |
| `ship(a, b)` | how well two things match, 0 to 100 | `reply(ship("tea", "milk"))` |
| `rate(thing)` | rates it from 0 to 10 | `reply(rate("pizza"))` |
| `fortune()` | a fortune cookie | `reply(fortune())` |
| `rps(choice)` | the bot's pick and win, lose or tie | `reply(rps("rock"))` |
| `ascii_art(text)` | big block letters, up to 21 | `reply(ascii_art("HI"))` |
| `emoji_mix(a, b)` | one emoji for the pair | `reply(emoji_mix("🐸", "👑"))` |

`ship`, `rate` and `emoji_mix` always say the same for the same things, and `ship` gives the same score as `!ship`. `rps` gives you two things, so catch both like `mine, result = rps(text)`.

### Luck

| Function | What it does | Example |
|---|---|---|
| `random()` | a number from 0 to 1 | `reply(random())` |
| `randint(low, high)` | a random whole number | `reply(randint(1, 10))` |
| `chance(percent)` | True that often | `reply(chance(25))` |
| `choice(list)` | one random thing from a list | `reply(choice(["tea", "coffee"]))` |
| `weighted(dict)` | a random pick where bigger numbers win more | `reply(weighted({"common": 9, "rare": 1}))` |
| `shuffle(list)` | the list in a random order | `reply(shuffle([1, 2, 3]))` |
| `sample(list, n)` | n random things from a list | `reply(sample([1, 2, 3], 2))` |

### Text

| Function | What it does | Example |
|---|---|---|
| `upper(text)` | all capitals | `reply(upper("hi"))` |
| `lower(text)` | no capitals | `reply(lower("HI"))` |
| `title(text)` | a capital on every word | `reply(title("hello there"))` |
| `capitalize(text)` | a capital on the first letter only | `reply(capitalize("hello there"))` |
| `strip(text, chars)` | cuts spaces off both ends, or those characters | `reply(strip("  hi  "))` |
| `split(text, separator)` | cuts text into a list | `reply(split("a,b", ","))` |
| `join(list, separator)` | sticks a list together | `reply(join(["a", "b"], " and "))` |
| `replace(text, old, new)` | swaps some text for other text | `reply(replace("hi bob", "bob", "ann"))` |
| `startswith(text, start)` | True if it starts with that | `reply(startswith("hello", "he"))` |
| `endswith(text, end)` | True if it ends with that | `reply(endswith("hello", "lo"))` |
| `contains(thing, value)` | True if it's in the text, list or dict | `reply(contains("hello", "ell"))` |
| `reverse(thing)` | text or a list backwards | `reply(reverse("hello"))` |
| `repeat(thing, n)` | text or a list n times over | `reply(repeat("ha", 3))` |
| `pad(text, n)` | adds spaces until it's n long | `reply(pad("hi", 5) + "!")` |
| `truncate(text, n)` | cuts it to n characters with ... at the end | `reply(truncate("a very long story", 10))` |
| `count(thing, value)` | how many times it's in there | `reply(count("banana", "a"))` |
| `words(text)` | a list of the words | `reply(words("hello there, bob"))` |
| `slug(text)` | lowercase with dashes | `reply(slug("My Cool Post"))` |
| `censor(text, words)` | stars out the words you pick | `reply(censor("i like cheese", ["cheese"]))` |
| `mock(text)` | lIkE tHiS | `reply(mock("like this"))` |
| `uwu(text)` | makes it uwu | `reply(uwu("hello there"))` |
| `str(value)` | turns anything into text | `reply("you have " + str(5))` |

### Numbers

| Function | What it does | Example |
|---|---|---|
| `abs(x)` | drops the minus | `reply(abs(-5))` |
| `round(x, n)` | rounds, with n decimals if you want | `reply(round(3.14159, 2))` |
| `floor(x)` | rounds down | `reply(floor(2.9))` |
| `ceil(x)` | rounds up | `reply(ceil(2.1))` |
| `min(list)` | the smallest one | `reply(min(3, 1, 2))` |
| `max(list)` | the biggest one | `reply(max(3, 1, 2))` |
| `sum(list)` | adds it all up | `reply(sum([1, 2, 3]))` |
| `avg(list)` | the average | `reply(avg([1, 2, 3]))` |
| `clamp(x, low, high)` | keeps a number between two others | `reply(clamp(15, 0, 10))` |
| `pow(x, n)` | x to the power of n | `reply(pow(2, 8))` |
| `sqrt(x)` | the square root | `reply(sqrt(16))` |
| `percent(part, whole)` | what percent one is of the other | `reply(percent(5, 20))` |
| `format_num(x)` | shortens big numbers, like 1.2k | `reply(format_num(1200))` |
| `roman(x)` | roman numerals, 1 to 3999 | `reply(roman(14))` |
| `ordinal(x)` | 1st, 2nd, 3rd | `reply(ordinal(2))` |
| `is_number(value)` | True if it's a number or looks like one | `reply(is_number("12"))` |
| `to_number(value, default)` | turns text into a number, or gives the default | `reply(to_number("12", 0))` |
| `int(value)` | a whole number, decimals cut off | `reply(int("12"))` |
| `float(value)` | a number that keeps its decimals | `reply(float("1.5"))` |
| `bool(value)` | False for 0, None and anything empty, otherwise True | `reply(bool("hi"))` |

### Lists

| Function | What it does | Example |
|---|---|---|
| `len(thing)` | how long it is | `reply(len([1, 2, 3]))` |
| `list(thing)` | makes a list, a fresh copy if it was one | `reply(list("abc"))` |
| `dict(pairs)` | makes a dict from pairs | `reply(dict([["a", 1]]))` |
| `range(start, end, step)` | a list of numbers, the end isn't in it | `reply(range(1, 4))` |
| `append(list, value)` | adds something to the end | `append([1, 2], 3)` |
| `remove(list, value)` | takes out the first one it finds | `remove([1, 2], 1)` |
| `pop(list, position)` | takes one out and gives it to you, the last one if you don't pick | `reply(pop([1, 2, 3]))` |
| `sort(list, key, backwards)` | puts it in order | `reply(sort([3, 1, 2]))` |
| `sorted(list, key, backwards)` | the same thing as sort | `reply(sorted([3, 1, 2]))` |
| `unique(list)` | takes out the repeats | `reply(unique([1, 1, 2]))` |
| `zip(a, b)` | pairs up 2 to 5 lists | `reply(zip([1, 2], ["a", "b"]))` |
| `enumerate(list, start)` | puts a number on each one | `reply(enumerate(["a", "b"], 1))` |
| `keys(dict)` | the names in a dict | `reply(keys({"a": 1}))` |
| `values(dict)` | the values in a dict | `reply(values({"a": 1}))` |
| `items(dict)` | both, as pairs | `reply(items({"a": 1}))` |
| `filter(list, function)` | keeps the ones where the function says True | `reply(filter(["1", "a"], is_number))` |
| `map(list, function)` | runs a function on each one | `reply(map(["a", "b"], upper))` |
| `find(list, function)` | the first one where the function says True, or None | `reply(find(["a", "1"], is_number))` |
| `any(list, function)` | True if at least one is | `reply(any([False, True]))` |
| `all(list, function)` | True if every one is | `reply(all([True, True]))` |
| `chunk(list, n)` | cuts it into lists of n | `reply(chunk([1, 2, 3], 2))` |
| `flatten(list)` | takes lists out of their lists | `reply(flatten([1, [2, 3]]))` |

### Time

| Function | What it does | Example |
|---|---|---|
| `now()` | the time right now, in seconds | `reply(now())` |
| `today()` | today's date | `reply(today())` |
| `weekday(when)` | what day it is | `reply(weekday())` |
| `is_weekend(when)` | True on Saturday and Sunday | `reply(is_weekend())` |
| `time_until(when)` | seconds until then | `reply(time_until("21:00"))` |
| `time_since(when)` | seconds since then | `reply(time_since("2026-01-01"))` |
| `countdown(when)` | time left, like 4d 3h | `reply(countdown("fri 18:00"))` |
| `format_time(when, style)` | shows a time as short, time, date, day or full | `reply(format_time("in 2h", "time"))` |
| `in_timezone(when, zone)` | what time that is somewhere else | `reply(in_timezone(now(), "Europe/London"))` |
| `parse_time(text)` | turns text into a time, or None | `reply(parse_time("tomorrow 9am"))` |

`when` can be a number from `now()` or text like `in 5m`, `21:00`, `fri 10:00` or `2026-12-25 18:00`. It all follows `EXTRA_TIMEZONE` (Asia/Singapore by default).

### Filter

| Function | What it does | Example |
|---|---|---|
| `normalize(text)` | undoes tricks like h3llo | `reply(normalize("h3llo"))` |
| `is_slur(text)` | True if the slur filter would catch it | `reply(is_slur(text))` |
| `is_porn(text)` | True if the dirty word filter would catch it | `reply(is_porn(text))` |
| `is_bad(text)` | True if either one would | `reply(is_bad(text))` |

They use the same filter that checks what scripts send, but they don't say which word it was.

## The word filter

It's always on for custom commands, even in groups with the bad word filter off.

- Scripts and packs are checked for slurs and porn when they're saved, and the bot won't save one that has any.
- Script, command and pack names can't have swear words in them either. If a name is refused, pick another one.
- Everything a script sends is checked for slurs, porn and swear words. That covers replies, edits, polls, questions, memes, voice notes, reminders, DMs and what the AI writes back. If something gets caught, the bot just stays quiet and the reason goes in the log. `!cmd test` shows you when that happens.
- Spelling it differently doesn't help, since look-alike letters, symbols and spaced out words are caught too.
- You can still save a script that looks out for a swear word, like `on "shit":`. It just can't say one back.

## Limits

- A script can be up to 4,000 characters, and it gets 100,000 steps, 3 replies, 3 reacts, 3 `run`s, 3 edits, 3 deletes, 1 pin, 1 poll, 1 voice note, 1 picture, 3 reminders, 1 DM and 1 post in another group each time it goes off. It can also ask, wait or use the AI 5 times in total, with one question at a time for each person and 5 scripts waiting in a group. A message can ping at most 5 people. Functions can call each other 100 levels deep, text can be 5,000 characters and lists can have 2,000 items. If a script goes over any of these or hits an error, it stops without sending or saving anything, and the reason goes in the log.
- Commands have a 3 second cooldown, keywords 15 seconds, join, leave and mention 10 seconds and votes 3. Keywords and events together go off at most 10 times a minute in each group.
- If one person sets off 10 keywords in a minute or 30 in 10 minutes, in any groups, the bot ignores their keywords everywhere without saying anything, so two bots can't keep replying to each other. It stops ignoring them once they've gone 2 minutes without saying one. Their `!commands` still work.
- Replies always go through the anti-ban queue, even for trusted users.
- Each person or group can have 100 things saved, with up to 2,000 characters in each, and there's a limit for the whole group on top of that. Everything is kept in `customcommands-state.json`. The message counts are in `groupstats-state.json`, which only has how many messages each person sent, when they were last seen and when they joined, never what they said. It starts counting once custom commands are on.
