Welkom bij de Frontend Applications wiki.
Hierin beschrijf ik mijn proces en maak ik aantekeningen van de theorie die ik gaandeweg leer.
Het doel is het bouwen van een verhalende applicatie met het gebruik van een frontend framework, in mijn geval: React

![voorbeeld applicatie](../../datavis/frontend-applicationGIF.gif)

## Favoriete components
```js
<Cities/>
<City/>
````

Cities is de section waarbinnen de verschillende barcharts gerenderd worden. Deze component beheert zijn eigen state en lifecycle methods, zowel op het veranderen van data als op het laden van de pagina. Daarnaast worden deze state behouden op page refresh en opnieuw ingeladen zodat de gebruikers hun data niet direct verliezen. 

https://github.com/SamSlotemaker/frontend-applications/blob/main/datavis/src/Cities.js
https://github.com/SamSlotemaker/frontend-applications/blob/main/datavis/src/City.js