# Moderation

khoibot has tools that can help with moderating Group Chats with a key-value based settings system.

The settings below are the chapter names.

To set a value of a key, use `!mod <key> <value>`. `!mod` on its own shows every setting and what it's set to now.

For the true/false ones, `on`, `off`, `yes`, `no`, `1` and `0` work too. Some settings got renamed (like `toggleai` to `aienabled`), and the old names still work.

## Communities

If the group is part of a WhatsApp community, the settings and warnings are shared with every group in that community. Change a setting in one group and it changes for all of them.

### communitywide

Whether this group shares with its community at all. Turn it off for a group that's just for bots, and it keeps its own settings and warnings.

Values: `true` or `false`

Default: `true`

### local

Keeps one setting to this group only. `!mod local welcomemsg` keeps this group's welcome message, `!mod local welcomemsg off` makes it follow the community again, and `!mod local` on its own lists them.

`trustedonly`, `raidmode` and slowmode are always per group.

## antibadword

Turns on the bot's moderation system. Requires the bot owner to run the moderation submodule with the bot.

Values: `true` or `false`

Default: `false`

## antibadwordnosay

Same as antibadword, but the bot never says anything in the chat. It only deletes the message.

Values: `true` or `false`

Default: `false`

## antibadwordreport

Adds an "if this is incorrect, please report it" line to the bot's moderation message.

Values: `true` or `false`

Default: `false`

## badwordlog

Shows how much information the bot will show in its moderation message.
- `silent`: Please be nice.
- `info`: Please be nice. Toxicity score: `average score`.
- `debug`: Please be nice. Debug: `every toxicity category ranked from highest score to lowest score`

Values: `silent`, `info` or `debug`

Default: `info`

## badwordthreshold

How sure the filter has to be before it deletes a message. Lower catches more, but gets things wrong more often. Trusted users only.

Values: a number from `0.5` to `0.99`, or `default`

Default: set by the bot owner/hoster (`0.9` if they didn't)

## welcomeenabled

Controls if the welcome message is enabled in a group chat.

Values: `true` or `false`

Default: `false`

## welcomemsg

The message shown when a new member joins a group chat (if enabled).

Placeholders: `[user]` -> The user who joined.

Values: `string`

Default: `Welcome to the group, [user]!`

## gamesenabled

Controls whether games are enabled in the group chat.

Values: `true` or `false`

Default: `true`

## casinoenabled

Controls whether the casino games (blackjack and slots) can be played in the group chat. This is separate from gamesenabled.

Values: `true` or `false`

Default: `false`

## pointsenabled

Turns on [casino points and ranks](gms#casino) in the group chat. Points are the same in every group, this only decides if they work here. Betting on blackjack and slots needs casinoenabled as well.

Values: `true` or `false`

Default: `false`

## gambleenabled

Turns on `!casino gamble` and `!casino duel`. Needs pointsenabled too.

Values: `true` or `false`

Default: `false`

## hotpotatoenabled

Controls whether hot potato can be played. A game that's already going still finishes when it gets turned off.

Values: `true` or `false`

Default: `true`

## gametimer

How long games last in this group, unless someone gives a time when starting one.

Values: a number of seconds from `10` to `3600`, or `off`

Default: `off` (every game uses its normal time)

## downloadsenabled

Controls whether `!song` and `!video` work in the group chat.

Values: `true` or `false`

Default: `true`

## aienabled

Controls whether !ai works in the group chat.

Values: `true` or `false`

Default: `true`

## edgypresetenabled

Lets people pick the edgy AI personality, which swears and makes crude jokes.

Values: `true` or `false`

Default: `false`

## drunkmodeenabled

Makes every text reply from the bot come out drunk.

Values: `true` or `false`

Default: `false`

## helpmenuenabled

Turns the help menu on for this group chat. (Theres a little secret :eyes:)

Values: `true` or `false`

Default: `false`

## trustedonly

When this is on, only trusted people and group admins can use the bot in the group chat.

Values: `true` or `false`

Default: `false`

## menudeletetime

How many seconds the !mod menu stays in the chat before the bot deletes it. 0 disables this function.

Values: `0` or a number from `15` to `60`

Default: `15`

## antispam

Deletes everything someone sends when they send too much too fast. Admins and trusted people are never counted, and the bot has to be an admin.

Values: `true` or `false`

Default: `false`

## spamaction

What else happens to a spammer.
- `delete`: only deletes the messages
- `warn`: deletes them and gives a warning
- `shush`: deletes them and shushes the person for a while (5 minutes unless you give a time, like `!mod spamaction shush 10min`)

Values: `delete`, `warn` or `shush [duration]`

Default: `warn`

## spammessages

How many messages someone can send inside the spamseconds window before it counts as spam.

Values: a number from `2` to `50`, or `default`

Default: `6`

## spamseconds

How long the spam window is, in seconds.

Values: a number from `2` to `120`, or `default`

Default: `8`

## spamcounts

What counts towards the spam limit. Pick one or more, like `!mod spamcounts stickers media`. Pictures, videos, voice notes and files count as media.

Values: `all`, or any of `messages`, `stickers` and `media`

Default: `all`

## raidmode

The panic button for when the group is getting flooded. It turns on a 10 second slowmode, blocks links, makes antispam strict and turns on trustedonly. Turning it off puts everything back how it was.

Values: `on` or `off`

Default: `off`

## disablelinking

Deletes messages with links in them. By default every link gets blocked, use linkblocklist to only block certain sites.

Values: `true` or `false`

Default: `false`

## disablelinkingnosay

Same as disablelinking, but the bot never says anything in the chat.

Values: `true` or `false`

Default: `false`

## linkblocklist

The websites to block when linking is disabled. If it is empty, every link gets blocked. Subdomains count as the main website.

Values: `add`, `remove` or `clear`, then a domain: `!mod linkblocklist add example.com`

Default: `empty`

## linkwhitelist

Websites that never get blocked, even if the blocklist (or the block everything rule) would catch them.

Values: `add`, `remove` or `clear`, then a domain

Default: `empty`

## linkexempt

Lets group admins and trusted people post links even when linking is disabled.

Values: `true` or `false`

Default: `true`

## warnenabled

Turns the [warn commands](commands#moderation-commands) on or off in the group chat.

Values: `true` or `false`

Default: `true`

## warntrusted

Controls whether trusted people and group admins can be warned. Even when they can, a warning never kicks or bans them.

Values: `true` or `false`

Default: `true`

## warnlimit

How many warnings someone can get before the bot does the warnaction.

Values: a number from `1` to `20`

Default: `3`

## warnaction

What the bot does when someone reaches the warnlimit. You can use them together, like `!mod warnaction kick ban 2h`, but shush can't go with kick.

Values: `kick`, `ban [duration]`, `shush [duration]` and `notify` (it just announces it), in any mix

Default: `notify`

## warnexpiry

Warnings older than this many days stop counting. 0 means they never expire.

Values: a number of days from `0` to `365`

Default: `0`

## warncurses

How many curse messages the bot has to delete within the warncursestime window before the person gets a warning. 0 turns it off.

Values: a number from `0` to `50`

Default: set by the bot owner/hoster

## warncursestime

How many minutes the warncurses window lasts.

Values: a number of minutes from `1` to `60`

Default: set by the bot owner/hoster
