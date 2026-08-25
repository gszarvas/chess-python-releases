# chess-python-releases
Public repository to release updated versions of my chess-in-python project
NOTE: all future versions will now be released on a playable website https://gszarvas.github.io/chess-web/

Packaged using pyinstaller

Playable chess game, including checks, checkmate, capturing, castling, en passant. User plays with white pieces, AI plays with black pieces. 
Click on any white piece to see its legal moves, and click any highlighted square to move the piece there. 
Click any other square to deselect the chosen piece, and select a piece again. 
Game ends by checkmate, stalemate, draw by threefold repetition or 50 moves.

This repo contains zip files for downloading the executable file to play the game. 
Download, extract the zip, run gui.exe to play the chess game.

Latest updates:
- Significantly reduced search time for the AI opponent
- Optimized in_check, evaluate_board
- Added basic transposition table, iterative deepening, and killer move search for more aggressive pruning and faster search time
- Added playable difficulties (depth) 5 and 6 to the game

Current version: 0.9.4






© 2026 Gergely Szarvas. All rights reserved.
