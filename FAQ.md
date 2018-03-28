# Getting Started

## How can I contribute to the project?
See [[Getting-Started]] and follow the instructions for running self-play training games.

## How do I just run the engine?
See [[Getting-Started]] and follow the instructions for running the engine. See also [[Running-LCZero-in-a-Chess-GUI]] for instruction on various popular GUIs.

# Current strength of Leela Chess

## The [Elo chart](http://lczero.org) seems inflated.
1) The chart is not calibrated to CCRL or any other common list. Instead it sets random play = 0 Elo.
2) The different points are calculated from self-play matches. Self-play tends to exaggerate gains in Elo compared to gains when playing other chess engines.

## Where can I find LCZero's current Elo?
Many people are keeping their own rating lists, see one [here](https://docs.google.com/spreadsheets/d/18UWR4FVhPi0vNwwPreu_avd9ycujGQ5ayR2LzJOWP4s). (TBD I think someone is keeping track of CCRL rating also?)

# Leela Chess output terms

## How does Leela Chess calculate the cp eval?
Leela uses a winrate score in the range [0,1]. Winrate is actually an expected score, including draws. This expected score is converted to a tranditional centi-pawn (cp) eval. Release v0.2 uses the formula: [`cp = -650 * log(1 / expected_score - 1)`](https://github.com/glinscott/leela-chess/blob/master/src/UCTSearch.cpp#L198). Future releases will tune this formula to match traditional cp evals.
