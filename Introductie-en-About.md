Ik wil een introductie en about pagina maken, om de applcatie iets meer uitleg te bieden.
Ik heb hiervoor 2 componenten aangemaakt:
```js
<Introduction heading={introHeading} text={introduction} />
<About />
```
Zoals je ziet heb ik dit expres op 2 verschillende manieren gedaan. 
De eerste introduction is een lege section die nog ingevuld moet worden, dit doe ik door props mee te geven met de tekst.
Het tweede component is al volledig en minder dynamisch, ik heb dit expres gedaan om te kijken wat ik leesbaarder vind.

Ik ben helaas niet tot een sterke conclusie gekomen, het voordeel aan het meegegeven van de tekst al prop is dat je hetzelfde component zou kunnen gebruiken voor de introductie en de about, echter zou je dan ook een algemene naam creeeren, waardoor het geheel minder leesbaar is. 
Daarnaast vind ik het nu prettiger editen wanneer ik de tekst in <about> moet aanpassen, inplaats van een variabele in app.js
