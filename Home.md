Welcome to the **CreativeGamesBot** wiki!

# Our game is named **"World of Crypto"** 
Our mission is to raise people's awareness about cryptocurrency in-game manner.
We mix real cryptocurrency marketplace references with fake(simulated) ones. It is based on the following assumptions:
* It is about cryptocurrencies. It is not real, but a close to real simulation
* [Telegram](https://telegram.org/apps) is a platform to play the game. For more details how Telegram game platform [works](https://core.telegram.org/bots/games)
* The game can be accessed and launched in different modes:
> * [directly](https://t.me/WorldOfCryptoCurrencyBot) in the bot chat, where only one user can play and see her score.
> * [promoted deep link](https://t.me/WorldOfCryptoCurrencyBot?game=MinerVsTrader) (bot vs player). Sending the game to one of the user groups. In this case, you build your audience. Scores displayed are applicable for that group only.
> * also, you can join the existing group which we have created for all. Use this group invitation to [join that group](https://t.me/joinchat/Y6cIEu03V1Y0YjRl)  and play. Players within that group can play many games (not only ours). Scores displayed are applicable for that group only.


There are 2 play modes:
* HTML5 game. The player is redirected outside Telegram to an external HTML5 game responsible to collect user scores and send back to the game
* Bot session, where the player interacts with bot directly in WorldOfCryptoCurrencyBot channel it start immediately.

We do not have HTML5 mode yet, so we just mockup and randomly redirect your request to one of many existing HTML5 crypto games. If you play the game in the group, you may be surprised to see that "Play" button redirects to different ones. Please do not be confused, it is part of the game plan (random factor). But when you play directly it starts the game immediately.

Potentially, our solution can host multiple games, like a box. You can see more details in [in the bot code](https://github.com/banban/CreativeGamesBot/blob/main/bot1.py) in the section named **#list of games to play randomly**.
By the way, we have an "easter egg game" inside of our bot. You can find it if you type **/shuffle** command.
Any moment you can type **/help** command to get more instructions.

At the moment our bot serves only 1 game - **MinerVsTrader**.
There are some rules behind the scene:
* Player has to choose a role: Miner or Trader
* Trader generates transactions in the blockchain and chooses which Miner will process them.
* Miner promotes commission rates for Traders, process transactions, and collect coins commission. Miner has to build farms to process transactions. Miners compete with other Miners for every Trader's transaction.
* The winner is the player with maximum coins collected and scored.

How it looks for one player:

![](https://github.com/banban/CreativeGamesBot/blob/main/game_sample.PNG)

How it looks in group with many games:

![](https://github.com/banban/CreativeGamesBot/blob/main/game_sample_in_group2.PNG)

How results of the game in group look like

![](https://github.com/banban/CreativeGamesBot/blob/main/game_sample_in_group.PNG)

