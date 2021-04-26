## Some structs we need

- Player
- Team (a Set of Players, maybe more?)
- Event/Play
- Game (a Vector of Plays, but also has associated information)

## Notes from the retrosheets documentation

[https://www.retrosheet.org/GameFiles.pdf](https://www.retrosheet.org/GameFiles.pdf)

1. `YYYYTTT`.EV[NA] Event/play files (documented [here](https://www.retrosheet.org/eventfile.htm)).  Each file has home games for one team fo r one season.
2.  `YYYY`.EB[NA] Box score files (documented [here](https://www.retrosheet.org/boxfile.txt)).  Each file has data for one league for one season.
3. `YYYY`LL.ED[NA] "Deduced" play/event records.  Same format as event/play files.


