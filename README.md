# Data vizualization

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

The indicators of the League of Legens matches for the first 10 minutes on a certain rating and the results of these matches were selected as visualization data.

The purpose of the work is to demonstrate data visualization skills and compile a short informative summary for the presentation of the work.

### What is League of Legends?

League of Legends is a team-based strategy game where two teams of five powerful champions face off to destroy the other’s base. Choose from over 150 champions to make epic plays, secure kills, and take down towers as you battle your way to victory.

### The map

Blue and Red team fight on the same map every game. Blue side is on the bottom-left corner, and Red side is on the upper-right corner. The map is symmetrical to its center. It is composed of 3 lanes (toplane, midlane, botlane) and jungle between them. Players pick position in accordance with the role they have decided in the champion select, and has to move from their respective Nexus to the correct position. Each time a player dies or decides to back, he spawns at his respective Nexus.

### Clear the path

Your team needs to clear at least one lane to get to the enemy Nexus. Blocking your path are defense structures called turrets and inhibitors. Each lane has three turrets and one inhibitor, and each Nexus is guarded by two turrets.

### Take on the jungle

In between the lanes is the jungle, where neutral monsters and jungle plants reside. The two most important monsters are Baron Nashor, the Heralds and the Drakes. Killing these units grants unique buffs for your team and can also turn the tide of the game.

Before the data was analyzed, only this general information about the game was known. The dataset contains preprocessed data, ready for analysis and operation. For each team, the dataset contains 19 identical indicators, which are presented below, as well as information about the winner of the corresponding match.

- **Wins** - 1 if the blue\red team has won, 0 otherwise
- **WardsPlaced** - Number of warding totems placed by the blue\red team on the map
- **WardsDestroyed** - Number of enemy warding totems the blue\red team has destroyed
- **FirstBlood** - First kill of the game. 1 if the blue\red team did the first kill, 0 otherwise
- **Kills** - Number of enemies killed by the blue\red team
- **Deaths** - Number of deaths
- **Assists** - Number of kill assists
- **EliteMonsters** - Number of elite monsters killed by the blue\red team (Dragons and Heralds)
- **Dragons** - Number of dragons killed by the blue team
- **Heralds** - Number of heralds killed by the blue team
- **TowersDestroyed** - Number of structures destroyed by the blue\red team
- **TotalGold** - blue\red team total gold
- **AvgLevel** - blue\red team average champion level
- **TotalExperience** - blue\red team total experience
- **TotalMinionsKilled** - blue\red team total minions killed (CS)
- **TotalJungleMinionsKilled** - blue\red team total jungle monsters killed
- **GoldDiff** - blue\red team gold difference compared to the enemy team
- **ExperienceDiff** - blue\red team experience difference compared to the enemy team
- **CSPerMin** - blue\red team CS (minions) per minute
- **GoldPerMin** - blue\red team gold per minute
