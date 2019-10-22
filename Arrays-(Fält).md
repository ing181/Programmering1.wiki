## Fält<br>
Deklareras på samma sätt som en unär (eng: unary) variabel. En unär variabel är en "vanlig" variabel. Som endast kan innehålla ett enda värde.<br>
EX:<br>
`int falt[10]; // En variabel av typen int (heltal) som kan innehålla 10 olika värden deklareras.`<br>
Tilldelning av värden. Siffran mellan [ och ] anger ett index. Indexeringen börjar med 0.<br>
EX:<br>
`falt[0] = -3; // falt, med index 0 tilldelas värdet -3`<br>
falt tilldelas 10 olika värden<br>
`for (int i=0; i<10; i++)`<br>
`{`<br>
&nbsp;&nbsp; `falt[i] = i;`<br>
`}`<br>