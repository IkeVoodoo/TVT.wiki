# What is TVT?

The Voodoo Tree (TVT for short) is a project made by IkeVoodoo, it is a minecraft plugin cluster that aims to give more functionality and protection to servers with simple installation and configuration. TVT is structured in layers, there is the "core", wich is the central plugin, it makes the whole TVT network work, then there are the "shields" or "layer protectors", a shield is a group of plugins wich "shields" TVT, they include:

AntiCheat (AC)
AntiRaid (AR)
AntiBotAttack (ABA)
AntiDDoS (ADDoS)
ServerUsageWatcher (SUW)

So now, lets explain them:

AC is a "AntiCheat" made for the sole purpose of finding cheaters and reporting them to the units wich analyze the report and ban if necessary

AR is a shield wich protects the server from raiding, and possibly crashing from the amount of players connecting

ABA detects whenever a bot attack is ongoing, whats the difference from a raid? its simple, a raid is made from actual people around the world, bot attacks on the other hand are programms lancuhed from set computers, with sole purpose of destruction

ADDoS is similar to AC and AR, but while AC and AR protect against actuall "players" connecting (players as, they have a character, can move, chat etc), ADDos protects against only connections wich just connect, and disconnect. repeatedly.

SUW is something special, as all the other shields (as of right now) protect against connections or cheating, this does not. it watches the usage of the server in ram, memory and tps, if the usage is too high in ram or tps (in tps meaning the dps is around 0-15) it will assume there are lag machines or intensive player activity, in that case it will report the usage level, going from 0 (a good usage but not massive) to 5 (alert, server usage to maximum, intensive actions needed), if nothing is done in the span of 15 minutes (it can vary based on the usage change), its going to shut down the server. while in memory it checks whenever the server machine (the computer or server in wich it is hosted) uses too much memory, wich can affect gamplay and if not dealt with it will not save anything untill it has more space.


(Anthing you see here might be/is in development)
