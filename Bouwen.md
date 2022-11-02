Voor de basic layouts heb ik alleen maar gebruik gemaakt van `grid-template-areas: `. Zo kon ik bij het bouwen alleen de componenten op de juiste plek zetten.

![image](https://user-images.githubusercontent.com/112861116/199027085-0841d031-df22-4866-acf8-606a42f0b3ea.png)


***



## Advanced layouts

### Layout 1

" . header header"'
"nav nav . "
" . main main"
" . footer footer";

Ook hier heb ik gebruik gemaakt van grid-template
"." heb ik gebruikt voor de lege vlakken

### Layout 2

   header {
      grid-area: header;
      transform: rotate(25deg);
    }

De code `transform: rotate(25deg);` zorgt ervoor dat de header 25 graden draait

### layout 3

   nav {
      grid-area: nav;
      grid-column: 1/3;
      grid-row: 2/3;
      z-index: 1;
      height: 12ch;
    }

Bij deze layout heb ik gebruik gemaakt van `z-index: 1;`. Hiermee heb ik de nav daar de voor grond geplaatst

### layout 4

    main {
      grid-area: main;
      transform: skewy(-10deg);
      transform-origin: 100%;
    }

Met de code `transform: skewy(-10deg);` heb ik de randen schuin kunnen zetten

### layout 5

 ` grid-template-rows: 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr;
      grid-template-columns: 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr;`

Ik heb een grid layout gemaakt met veel vakjes. Door middel van `z-index: 1;` heb ik componenten naar de voorgrond kunnen krijgen.

### layout 6

Ook hier heb ik door middel van `z-index: 2;` componenten naar voor en achtergrond kunnen plaatsen.

### layout 7

`transform: rotate(45deg);`

Met deze code kan je componenten 45 graden  laten draaigen.

### layout 8

`        grid-template-rows: 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr;
          grid-template-columns: 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr;`
Ik heb een grid layout gemaakt met heel veel vakjes. Vervolgens heb ik de componenten er ingezet. Ook weer doormiddel van `z-index` kon ik items voor of achter elkaar zetten. Bij de Header en de Footer heb ik gebruik gemaakt van `transform: rotate(30deg);` om ze een aantal graden laten draaien.


