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

## Notes on chadwick data repository

- `YYYY`SKED.txt is full year's schedule for both leagues. Example record:
    - `"20160404","0","Mon","BOS","AL",1,"CLE","AL",1,"D","Cold","20160405"`
- `XXXYYYY`.ROS is team roster for year.  Example record:
    - `david004,Davidson,Daniel,L,L,ANA,P`


## Other

For useful ways to aggregate and split retrosheet data, see [https://github.com/chadwickbureau/retrosplits](https://github.com/chadwickbureau/retrosplits).

Consider using schedule files to identify all scheduled games as key into records of games in event/play files.
