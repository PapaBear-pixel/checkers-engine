# Tiny checkers engine

An original alpha-beta checkers engine in one `main.py` (2,775 bytes,
Python standard library only), built for make.fun's "The strongest
checkers engine in 4 KB of Python" bounty. `main.py` is a compressed
payload (zlib, explicitly allowed by the rules) that unpacks to the
readable source. See `model.md` for the search, evaluation and measured
strength (about 1,200 Elo in practice trials).
