# Introduction

LCZero utilizes the UCI (Universal Chess Interface) protocol, and hence can be run in any Chess GUI that supports that protocol.
Engine-specific settings have to be provided via the command line, since the facility to do so via the GUI isn't available yet.

Currently, the engine supports the following command line parameters:
|---|---|
|-h [ --help ]|Show command line options.|
|---|---|
-t [ --threads ] arg (=2)    Number of threads to use.
-p [ --playouts ] arg        Weaken engine by limiting the number of playouts. Requires --noponder.
-r [ --resignpct ] arg (=10) Resign when winrate is less than x%.
-n [ --noise ]               Apply dirichlet noise to root.
--randomize                  Randomize move selection at root (only useful for training).
-s [ --seed ] arg            Random number generation seed.
-w [ --weights ] arg         File with network weights.
-l [ --logfile ] arg         File to log input/output to.
-q [ --quiet ]               Disable all diagnostic output.
--noponder                   Disable thinking on opponent's time.
--start arg                  Start command {train, bench}.
--supervise arg              Dump supervised learning data from the pgn.
--gpu arg                    ID of the OpenCL device(s) to use (disables autodetection).
--full-tuner                 Try harder to find an optimal OpenCL tuning.
--tune-only                  Tune OpenCL only and then exit.

# Setup guides for specific Chess GUI's
## Arena