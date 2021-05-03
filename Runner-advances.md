COPIED FROM RETROSHEET DOCS

# Event advances


In addition to base runner movements, the advance portion of an event indicates fielding, errors and has the indicators indicating if a run is unearned and if an RBI is or is notcredited.


Bases are represented by one of five characters, 1 for first, 2, 3 and B or H for home. B is used when a batter advance must be explicitly given. Scoring is indicated by a successful
advance that reaches home, H.

Separate advances are given for each runner on base and are separated by a semicolon, ";". When more than one runner advance is given for a play they are ordered starting with the runner on third base and ending with the batter.


Advances may include additional information in the form of one or more parameters specified as a parenthesized strings of characters. When more than one parameter is given on an advance they are individually parenthesized.


A successful advance is given in the form 1-2. The dash "-" indicates a successful advance. Multiple base advances are indicated with the same notation: `B-2, 1-3, 1-H, 2-H`. 


    play,1,1,marte001,32,BBCBFFB,W.2-3;1-2
  
    play,3,1,stilk001,11,CBX,S7/F7S.2-H;B-2



A runner put out at a particular base is indicated by the "X": `2X3`, `1XH`. When a runner is out the advance gives the fielding information as a parameter specifying the fielders. The last fielder gets credit for the put out and the others get assists.


    play,4,1,stubf001,32,CBFBBFFS,K/DP.1X2(26)
  
    play,6,0,murre001,22,BSFFBX,9/F9LS/FDP.3XH(92)

  
    play,4,0,blauj001,01,CX,S8/L78.BX2(8434)


Fielding errors are indicated by including an E in the parameter following an advance. The fielder following the E is charged with the error.


    play,3,0,fielc001,00,X,S7/L7LD.3-H;2-H;BX2(7E4)

Following a second baseman error the batter is safe at second. The error indicator negates the out. The left fiellder is credited with an assist.
  
    play,7,0,puckk001,01,CX,S5/G5.1-3(E5/TH)

The parameter in this play attributes a throwing error to the third baseman. A base indicator may follow `TH`, `TH2` for example.



Parameters are used to indicate if a run is unearned (UR) and if RBI is to be credited (RBI) or not (NR), (NORBI). When these parameters are not present, normal rules are followed.


    play,9,0,davie001,30,BBBB,W+PB.3-H(NR);1-3

The run scored on the passed ball is not credited as an RBI to the batter.
  
    play,8,1,sax-s001,22,BCFBFX,S4/G34.2-H(E4/TH)(UR)(NR);1-3;B-2

Three parameters are given on the 2-H advance. The first indicates a second baseman throwing error, the second indicates it is an unearned run and the third indicates no RBI.


  
    play,2,1,willk001,11,BFX,E6/G6.3-H(RBI);2-3;B-1

In this play an RBI is given to the batter.



Interference can be indicated with an advance parameter. An alternative way of writing this is `(5/INT)`.


    play,2,0,stanp001,12,CCBX,S/L9S.3-H;2X3(5/INT);1-2

    com,"$Gonzalez out for grabbing coach on way back to 3B"

Team unearned runs are indicated by `TUR` in cases with more than one picther in the inning and the current pitcher is to be charged with an earned run.

    play,5,1,ashba001,??,,S9.3-H(TUR);2-H(TUR);1-3;BX2(93)

A `U` appearing in a fielding sequence indicates the fielder handling the ball is unknown.


    play,7,0,perrg001,21,B.BFX,S8.2-H;BX2(8U3)

In the `8U3` sequence most likely the `U` is the shortstop or second baseman.

Advance parameters provide an alternative way of indicating wild pitches and passed
balls.


    play,5,0,feldm001,22,1LPB>F1S,K.1-2(WP)
