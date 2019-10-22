`#include <string>`

`string s, s1; // Deklaration`
`s = "Hej";  // Tilldelas ett värde`
`s1 = " du!";`

`// Konketenering (ihopslagning)`
`string s2 = s+s1+" Pelle!"  // + tecknet används för att slå ihop c++ strängar (string)`

`// Kollar hur många tecken det finns i strängen. Returnerar ett heltal som anger antalet tecken`
`int antal = s.size(); // antal tilldelas heltalet 3 `

`// Leta efter ett speciellt tecken, ett returnerat heltal anger positionen. Hittas inte`
`// tecknet returneras -1`
`s.find('e'); // returnerar 1`
`s.find('p'); // returnerar -1`

`// Leta efter en delsträng, ett returnerat heltal anger positionen av första tecknet i delsträngn. Hittas inte`
`// delsträngen returneras -1`
`s.find("ej"); // returnerar 1`
`s.find('em'); // returnerar -1`

`// Plocka ut delsträngar ur en sträng`
`string delstring = s.substr(1,2); // delstring plockar ut från position 1 och 2 stycken tecken. `
                                  `// Får innehållet "ej"`



