# khoibot's Games

Games are *very* important. Trust me.

Most games take `hint`, up to 2 per game. The first one only works a little while after the game starts, and there's a short wait between hints. The luck games (coin, roll, rps, slots, hot potato) don't get hints, and crossword hints have no limit.

Some games also take a time, like `!decrypt 2m` or `!math 90s`, and a mod can set a default with [gametimer](moderation#gametimer).

## Decrypt

The bot will choose a word, and hide most of the letters. The job of the players is to guess the original word. Every 30 seconds, the bot will reveal another letter. Stuck? `!decrypt hint` gives you a hint.

## Anagram

The bot will choose a word, and shuffle the letters, where the players will have to guess the original word. `!anagram hint` gives a hint and `!anagram skip` skips the word.

## Numguess

The bot will choose a number from 1 to the set maximum number, and you will have to guess that number.

Every time you guess a number, the bot will tell you whether its number is higher, lower or is correct.

Use `!numguess [max]` to pick the maximum number, and `!numguess hint` if you need a hint.

## Wordle

One shared 5 letter wordle for the whole group, with 6 guesses. Send a guess with `!wordle <word>`, ask for a hint with `!wordle hint` and give up with `!wordle cancel`.

## Wordchain

Take turns saying a word that starts with the last letter of the one before. Words have to be real (the bot checks a dictionary), can't be repeated, and spam like `iiiiiii` doesn't count. `!wordchain hint` suggests a word and `!wordchain cancel` ends the game. It also ends by itself when the group goes quiet for a minute.

## Hangman

Guess the word one letter at a time, or send the whole word if you know it. Six wrong guesses and the man is hanged. `!hangman hint` shows you a letter and `!hangman cancel` stops the game.

## Trivia

A multiple choice question for the group. Answer with A, B, C or D, and a wrong answer puts you out for that question. `!trivia hint` rules out a wrong answer.

## Math

A math game. The bot asks a question and the first person to send the right answer wins. Start it with `!math [level]`, and leave the level out to get a random one. `!math hint` gives a hint and `!math cancel` ends the game.

The levels are `easy`, `medium`, `hard`, `impossible` and `asian`. A random level never picks impossible or asian, you have to ask for those.

A game ends by itself if nobody gets it in time, and the harder the level the more time you get:

- `easy`: 60 seconds
- `medium`: 90 seconds
- `hard`: 2 minutes
- `impossible`: 3 minutes
- `asian`: 5 minutes

There is also a short cooldown between games in the same group, 20 seconds by default (the bot owner/hoster can change it in `.env`).

## Minesweeper

Clear the board without hitting a mine. Anyone in the group can play. Start with `!minesweeper [easy|medium|hard]`, then send `dig b3` to open a square or `flag b3` to mark one. Your first dig is always safe. `!minesweeper hint` points out a safe square and `!minesweeper cancel` ends the game.

## Crossword

A small crossword for the whole group. Answer by number, like `1 across word` or `3d word`. `!crossword hint` fills in a letter and `!crossword cancel` stops it.

## Hot Potato

Pass the potato on before the fuse runs out. Whoever is holding it when it blows up loses. Start a game with `!hotpotato`, and the person holding the potato passes it with `!pass @user`. `!hotpotato cancel` ends it. A mod can turn it off with [hotpotatoenabled](moderation#hotpotatoenabled).

## Tournaments

A tournament runs a series of [decrypt](#decrypt) or [math](#math) rounds for the whole group.

- `!tournament create [points]` opens the tournament lobby
- `!tournament join` makes you join the tournament
- `!tournament start [decrypt|math]` starts the rounds
- `!tournament status` shows the current status
- `!tournament cancel` cancels it, as the name implies (its not that hard to understand if you have common sense ;D)

If nobody gets a round in time, the next one starts anyway. There are no hints in tournaments.

## Tic-tac-toe

Start a match with `!ttt`. The other player can join with `!ttt join`, or you can play the bot with `!ttt ai`. Send a square from 1 to 9 to play your move, and use `!ttt cancel` to stop. `!ttt hint` only works against the bot.

## Connect 4

Same idea as tic-tac-toe. Start with `!connect4`, the other player joins with `!connect4 join`, or play the bot with `!connect4 ai`. Send a column from 1 to 7 to drop your piece. `!connect4 hint` works against the bot, and `!connect4 cancel` stops the game.

## Rock paper scissors

Play the bot with `!rps <rock|paper|scissors>`.

## Chess

Play another person or the bot. Start with `!chess`, and the other player joins with `!chess join`. To play the bot use `!chess ai [easy|medium|hard]`. Moves are plain messages like `e4` or `Nf3`. `!chess resign` makes you resign, `!chess draw` initiates a draw, and `!chess cancel` stops the game. `!chess hint` works when you're playing the bot.

## Blackjack and Slots

Casino games are off by default. A mod turns them on with [casinoenabled](moderation#casinoenabled), and they stay separate from the normal games setting.

`!blackjack` deals you a round against the bot. Reply `hit` or `stand`, use `!blackjack hint` if you're not sure, and `!blackjack cancel` to stop. `!slots` is a normal slots game.

If [points](#casino) are on too, you can bet them: `!blackjack <bet>` or `!slots <bet>`. Blackjack pays 1 to 1 (2.5 to 1 for a natural). Slots pay 1.5x for a pair, 5x for three of a kind and 15x for triple sevens.

## Casino

Points and ranks for the whole bot. They're off until a mod turns on [pointsenabled](moderation#pointsenabled). Your balance is the same in every group, and everyone starts with 1,000.

Your points decide your rank: Bronze, Silver, Gold, Platinum, Diamond, Master and Legend. With the normal start of 1,000 that's 1,500 for Silver up to 40,000 for Legend.

You get points from:

- Winning games. Harder games and fewer hints pay more, wins close together add a streak bonus, and beating the bot pays less than beating a person.
- `!casino daily`, once a day. The richer you are the less it gives, but claiming every day adds a bonus.
- Chatting, a little bit at a time.
- Being in the top 3 earners of the week (it resets on Monday, Singapore time).
- Someone sending you some with `!casino give @user <amount>` (there's a 10% fee).

Useful commands:

- `!casino` shows your rank and place, and `!casino rank @user` shows someone else's
- `!casino top` shows the top 10
- `!casino weekly` shows this week's top earners
- `!casino loan <amount>` borrows points, with interest every 12 hours. Half of what you earn goes to the loan until it's paid. `!casino repay <amount|all>` pays it back
- `!casino invest buy <ticker> <points>` buys real stocks or crypto (like AAPL or BTC-USD) at the live price, 1 point = $1. `!casino invest sell <ticker> <points|all>` sells, `!casino invest price <ticker>` checks a price and `!casino invest` shows what you own
- `!casino save <points> <time>` locks points away (3 hours to 30 days) and pays them back with interest. `!casino withdraw <number>` takes one out early, but you lose the interest

Gambling needs [gambleenabled](moderation#gambleenabled) as well. `!casino gamble <amount|half|all>` has a 45% chance to double your bet, and `!casino duel @user <amount>` challenges someone, who has a minute to send `!casino duel accept`.

Group admins and trusted users can hand out free points with `!casino givepts @user <amount>`, or by replying to someone.
