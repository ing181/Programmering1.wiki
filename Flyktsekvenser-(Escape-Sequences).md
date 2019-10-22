`\` har en speciell betydelse<br>
1. Den talar om att nästa tecken INTE är ett specialtecken<br>
När vi skriver ut en textsträng använder vi specialtecknet " för att tala om att strängen startar och " för att tala om att strängen slutar.<br>
EX:<br>
`cout << "Hej på dig världen!"; // Utskrift Hej på dig världen! "Dubbelfnuttarna skrivs inte ut`<br> 
För att skriva ut en "dubbelfnutt" använder vi \ (backslash) för att tala om att dubbelsnutten INTE är ett specialtecken utan ska skrivas ut som ett vanligt tecken.<br>
EX:<br>
cout << "&bsol;"Hej på dig världen!&bsol;""; // Utskrift: "Hej på dig världen!"<br>
Samma sak med andra specialtecken.<br>
[Escape Sequence](https://www.austincc.edu/rickster/COSC1320/handouts/escchar.htm)<br>

2. Den talar om att nästa tecken ÄR ETT specialtecken<br>
`cout << "Hejsan\nAlla";`<br>
Utskrift:<br>
`Hejsan`<br>
`Alla`<br>
Utskriften radbryts vid &bsol;n n är inget vanligt n utan betyder newline (nyrad)<br>
