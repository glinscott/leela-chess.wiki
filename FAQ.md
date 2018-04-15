# Getting Started

## How can I contribute to the project?
See [[Getting Started]] and follow the instructions for running self-play training games.

## How do I just run the engine?
See [[Getting Started]] and follow the instructions for running the engine. See also [[Running Leela Chess Zero in a Chess GUI]] for instruction on various popular GUIs.

# Current strength of Leela Chess Zero

## The [Elo chart](http://lczero.org) seems inflated.
1) The chart is not calibrated to CCRL or any other common list. Instead it sets random play = 0 Elo.
2) The different points are calculated from self-play matches. Self-play tends to exaggerate gains in Elo compared to gains when playing other chess engines.

## Where can I find Leela Chess Zero's current Elo?
Many people are keeping their own rating lists, here are some examples:
* [LCZ vs Stockfish](https://docs.google.com/spreadsheets/d/18UWR4FVhPi0vNwwPreu_avd9ycujGQ5ayR2LzJOWP4s)
* [LCZ CCRL Estimate](https://docs.google.com/spreadsheets/d/1XSJiCcQpCLv0fNwrUn7jXjdkZFU63YFEWpdXv6dSSg0)
* [CCLS Rating for LCZ](https://cdn.discordapp.com/attachments/425419999096733706/434536786748899329/unknown.png)
* [LCZ Basic Checkmates](https://docs.google.com/spreadsheets/d/1uY7fplZzeXi8H52LK0L6Do2oYgF1v5VW3K_AjNS8l0M)
* [LCZ vs SF Time Handicap](https://docs.google.com/spreadsheets/d/1zcXqNzLNBT8RjTHO_AppL6WN0j8TGmOIh6osLPmaB6E)

## Can I watch Leela Chess Zero play somewhere?
Some people stream test matches against other engines frequently, notable streams include:
* [CMCanavessi](https://twitch.tv/ccls)
* [jjosh](https://www.twitch.tv/jjoshua2)
* [y_Sensei](https://www.twitch.tv/y_sensei)
* [Edosan](https://www.twitch.tv/edosani)


# Leela Chess Zero output terms

## How does Leela Chess Zero calculate the cp eval?
Leela Chess Zero uses a winrate score in the range [0,1]. Winrate is actually an expected score, including draws. This expected score is converted to a traditional centi-pawn (cp) eval. Release v0.6 uses the formula: [`cp = 162 * tan(3.14 * (expected_score - 0.5))`](https://github.com/glinscott/leela-chess/blob/master/src/UCTSearch.cpp#L198). Future releases will tune this formula to match traditional cp evals.
