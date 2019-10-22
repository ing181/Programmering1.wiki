`#include <string>`

`string s, s1; // Deklaration`<br>
`s = "Hej";  // Tilldelas ett värde`<br>
`s1 = " du!";`<br>

Konketenering (ihopslagning)<br>
`string s2 = s+s1+" Pelle!"  // + tecknet används för att slå ihop c++ strängar (string)`<br>

Kollar hur många tecken det finns i strängen. Returnerar ett heltal som anger antalet tecken<br>
`int antal = s.size(); // antal tilldelas heltalet 3 `<br>

Leta efter ett speciellt tecken, ett returnerat heltal anger positionen. Hittas inte tecknet returneras -1<br>
`s.find('e'); // returnerar 1`<br>
`s.find('p'); // returnerar -1`<br>

Leta efter en delsträng, ett returnerat heltal anger positionen av första tecknet i delsträngn. Hittas inte delsträngen returneras -1<br>
`s.find("ej"); // returnerar 1 // Flera tecken, en sträng dubbla citattecken`<br>
`s.find('e'); // returnerar 1 // Ett tecken enkla citattecken`<br>
`s.find("em"); // returnerar -1`<br>

Plocka ut delsträngar ur en sträng<br>
`string delstring = s.substr(1,2); // delstring plockar ut från position 1 och 2 stycken tecken. `<br>
                                  `// Får innehållet "ej"`<br>

string kan hanteras genom index<br>
`string test = "Superettan";`<br>
`cout << test[2]; // Skriver ut p på skärmen`<br>
`char bokstav = test[0] // Tilldelar bakstav värdet 'S'`<br>

**Problem vid inmatning från tangentborde**t<br>
`string namn;`<br>
`cin >> namn; // Inmatning från tangentbordet`<br>
Matar du in något som innehåller ett mellanslag, avbryts inmatningen när du kommer till mellanslaget (blanktecken).<br>
EX:<br>
`cin >> namn`<br>
`Kalle Karlsson // Användaren matar in Kalle Karlsson`<br>
`cout << namn // Kalle matas ut`<br>
Lösning<br>
`getline(cin, namn); // inmatning från cin (tangentbordet) till variabeln namn. Kalle Karlsson matas in`<br>
getline läser in en hel rad, tills nyradstecknet (`'\n'`) påträffas. När du trycker Enter skickas dina inmatade tecken iväg fram till nyradstecknet och inmatningen avslutas.<br>

Efter inmatning med<br>
`cin >> variabel;`<br>
ligger nyradstecknet ligger kvar, vilket orsakar nästa problem.<br>
Nu ligger nyradstecknet först, i vad som kallas tangentbordsbufferten. Om vi använder getline kommer inget att matas in. nyradstecknet ligger först så inmatningen avbryts direkt.<br>
Lösning<br>
`cin.ignore(1000,'\n');`<br><br>
Detta "rensar tangentbordsbufferten", tar bort nyradstecknet. Nu går det att använda `getline` igen.<br>
<hr>

![DevC++](https://github.com/ing181/Programmering1/blob/master/bild/ignore.png)
