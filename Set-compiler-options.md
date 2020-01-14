# Gör DevC++ extra grinig

För att få så bra hjälp som möjligt av kompilatorn kan man ange olika villkor för kompileringen.

Gå till `"Tools" -> "Compiler options...`", fliken `"General"`<br>

<img src="https://github.com/ing181/Programmering1/blob/master/bild/compiler_options.png" alt="Compiler Options"><br>
kryssa i _"Add the following commands when calling the compiler."_<br>
och klistra in detta:<br>

`-Werror -Wall -Wextra -pedantic -Wcast-align -Wcast-qual -Wctor-dtor-privacy -Wdisabled-optimization -Wformat=2 -Winit-self -Wlogical-op -Wmissing-include-dirs -Wnoexcept -Wold-style-cast -Woverloaded-virtual -Wredundant-decls -Wshadow -Wsign-promo -Wstrict-null-sentinel -Wstrict-overflow=5 -Wundef -Wno-unused -Wno-variadic-macros -Wno-parentheses -fdiagnostics-show-option`

## Du slipper till exempel detta fel<br>
<img src="https://github.com/ing181/Programmering1/blob/master/bild/variable_length_array2.png" alt="Compiler error"><br>
_variable size arrays are forbidden in C++_<br>

Alla variabler måste definieras innan kompileringen<br>
FEL!<br>
`int antal = 4;`<br>
`int falt[antal];`<br>

RÄTT!<br>
`const int antal = 4;`<br>
`int falt[antal];`<br>

<br>

## Lösning (Kursen Programmering 2, C++)<br>
`int antal = 4;`<br>
`int *falt = new int[antal]`;

