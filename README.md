# Tiny checkers engine

A checkers engine in 4 KB of Python: alpha-beta search with a transposition
table, killer and history move ordering, capture extensions, and a material
plus piece-square evaluation. It plays the house ladder through the env at
MAKEFUN_ENV_URL, to a fixed node budget per move, never a clock.

main.py is the packed entrypoint; engine.py is the readable source it was
packed from (makefun compress).
