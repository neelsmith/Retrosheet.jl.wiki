# `start` and `sub` records


1. The first field is the Retrosheet player id, which is unique for each player.
2. The second field is the player's name.
3. The next field is either 0 (for visiting team), or 1 (for home team).
4. The next field is the position in the batting order, 1 - 9. When a game is played using the DH rule the pitcher is given the batting order position 0.
5. The last field is the fielding position. The numbers are in the standard notation, with designated hitters being identified as position 10. On sub records 11 indicates a pinch hitter and 12 is used for a pinch runner.