In de bouw/ontwerpfase ben ik begonnen met het identificeren van welke elementen vaker terugkomen in de living styleguide. Hieronder zie je hoe ik kleuren en  heb omgetoverd in custom properties. Daarnaast heb ik ook de teksten en de border-radius een grootte gegeven. Door dit in de root in te voeren, kan je ervoor zorgen dat je makkelijk voor alle teksten weet hoe groot ze moeten zijn en welke kleuren ze moeten hebben vanuit de huisstijl.

## Custom properties
```CSS
/* Alle custom properties */
:root {
    --primary-color-orange: #F7A100;
    --secundary-color-lightblack:#333333; 
    --accent-color-white: #FFFFFF;
    --font-size-heading: 24px;
    --font-size-paragraph: 16px;
    --border-radius: 8px;
```
Hier zie je hoe ik de kleuren apart een naam heb gegeven. Ik heb ervoor gekozen om een zo duidelijk mogelijke benaming te geven, zodat het voor iedereen duidelijk is om welke kleur het gaat.
```
    --primary-color-orange: #F7A100;
    --secundary-color-lightblack:#333333; 
    --accent-color-white: #FFFFFF;
```

## Structuur
Vervolgens structuur. Ik heb deze aangepast door alle html en css elementen op de juiste volgorde weer te geven. Zo heb ik bijvoorbeeld alle 'boxen' in de juiste volgorde onder elkaar gezet. Daarnaast heb ik ervoor gezorgd dat de html er visueel gezien goed uitziet door 'format document' in te klikken in vs code. Ten slotte heb ik overal duidelijke comments geplaatst, zodat je duidelijk kunt navigeren naar de juiste elementen.

Dit zijn een aantal comments die ik heb gebruikt:

```
/* Alle custom properties */
/* Type tekst */
/* Grootte en plek van de boxen */
<!-- Alle main stukken met vlakken erin -->
```

Hier zie je alle boxen op de juiste volgorde:

```
  <div id='box'>
    </div>
    <div id='box2'>
    </div>
    <div id='box3'>
    </div>
```