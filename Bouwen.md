Voor de basic layouts heb ik alleen maar gebruik gemaakt van `grid-template-areas: `. Zo kon ik bij het bouwen alleen de componenten op de juiste plek zetten.

![image](https://user-images.githubusercontent.com/112861116/199027085-0841d031-df22-4866-acf8-606a42f0b3ea.png)


***



## Advanced layouts

### Layout 1
![image](https://user-images.githubusercontent.com/112861116/199474016-e9ab5613-4732-47bc-9315-02b7fe94ce8d.png)

" . header header"'
"nav nav . "
" . main main"
" . footer footer";

Ook hier heb ik gebruik gemaakt van grid-template
"." heb ik gebruikt voor de lege vlakken

### Layout 2
![image](https://user-images.githubusercontent.com/112861116/199474082-a1087a27-d25a-4bd6-897b-d7efb6157001.png)

   header {
      grid-area: header;
      transform: rotate(25deg);
    }

De code `transform: rotate(25deg);` zorgt ervoor dat de header 25 graden draait

### layout 3
![image](https://user-images.githubusercontent.com/112861116/199474149-2d9c3d4c-bfe9-4c36-9628-5ced34b724b5.png)

   nav {
      grid-area: nav;
      grid-column: 1/3;
      grid-row: 2/3;
      z-index: 1;
      height: 12ch;
    }

Bij deze layout heb ik gebruik gemaakt van `z-index: 1;`. Hiermee heb ik de nav daar de voor grond geplaatst

### layout 4
![image](https://user-images.githubusercontent.com/112861116/199474256-39907e31-f5dc-493a-8bad-4c45cd7a3ae1.png)

    main {
      grid-area: main;
      transform: skewy(-10deg);
      transform-origin: 100%;
    }

Met de code `transform: skewy(-10deg);` heb ik de randen schuin kunnen zetten

### layout 5
![image](https://user-images.githubusercontent.com/112861116/199474328-279ca35e-4027-4ec1-8874-fd87a85f45ec.png)

 ` grid-template-rows: 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr;
      grid-template-columns: 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr;`

Ik heb een grid layout gemaakt met veel vakjes. Door middel van `z-index: 1;` heb ik componenten naar de voorgrond kunnen krijgen.

### layout 6
![image](https://user-images.githubusercontent.com/112861116/199474385-f3bc62f4-a09e-45a4-a044-5398cd21da48.png)

Ook hier heb ik door middel van `z-index: 2;` componenten naar voor en achtergrond kunnen plaatsen.

### layout 7
![image](https://user-images.githubusercontent.com/112861116/199474462-496adc60-d3cb-427f-94df-6d9948034472.png)

`transform: rotate(45deg);`

Met deze code kan je componenten 45 graden  laten draaigen.

### layout 8
![image](https://user-images.githubusercontent.com/112861116/199474519-5f7ad173-914f-481b-9d19-89227fe86376.png)

`        grid-template-rows: 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr;
          grid-template-columns: 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr;`
Ik heb een grid layout gemaakt met heel veel vakjes. Vervolgens heb ik de componenten er ingezet. Ook weer doormiddel van `z-index` kon ik items voor of achter elkaar zetten. Bij de Header en de Footer heb ik gebruik gemaakt van `transform: rotate(30deg);` om ze een aantal graden laten draaien.


