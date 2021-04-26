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

## Schedule files

See [https://www.retrosheet.org/schedule/index.html](https://www.retrosheet.org/schedule/index.html)

Field(s)      Meaning
   1          Date in the form "yyyymmdd"
   2          Number of game:
                     "0" - a single game
                     "1" - the first game of a double header including separate admission doubleheaders
                     "2" - the second game of a double header including separate admission doubleheaders
   3          Day of week("Sun","Mon","Tue","Wed","Thu","Fri","Sat")
   4-5        Visiting team and league
   6          Season game number for visiting team
   7-8        Home team and league
   9          Season game number for home team
   10         Day (D), Night (N), Afternoon (A), Evening (E for twinight)
   11         Postponement/cancellation indicator (more detail below)
   12         Date of makeup if played in the form "yyyymmdd" (more detail below)


## Notes on chadwick data repository

- `YYYY`SKED.txt is full year's schedule for both leagues. Example record:
    - `"20160404","0","Mon","BOS","AL",1,"CLE","AL",1,"D","Cold","20160405"`
- `XXXYYYY`.ROS is team roster for year.  Example record:
    - `david004,Davidson,Daniel,L,L,ANA,P`


## Other

For useful ways to aggregate and split retrosheet data, see [https://github.com/chadwickbureau/retrosplits](https://github.com/chadwickbureau/retrosplits).

Consider using schedule files to identify all scheduled games as key into records of games in event/play files.
