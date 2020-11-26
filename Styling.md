Voor styling heb ik style.css gebruikt, en niet de styling in de components zelf. Ik heb online meerdere voorbeelden gezien waar beide gebruikt werden, maar voor mij was het het meest intuitief om het in een apart css bestand te typen en prettiger om te onderhouden.

Daarnaast zegt de react documentatie het volgende:

"_**Are inline styles bad?**_
_CSS classes are generally better for performance than inline styles._"

Hierdoor ben ik volledig over gestapt op een extern style.css bestand en het gebruiken van classNames in mijn components. 

Voor het styling van de applicatie heb ik gekozen voor meerder schermen, waarbij 1 component steeds een volledig scherm in beslag neemt.

## scrollen en d3
Mijn scatterplot gebruikt een zoom functionaliteit doormiddel van scrollen, en hierdoor werkt dit niet fijn met het scrollen van de pagina.
Ik heb er daarom voor gekozen om de applicatie geen overflow te geven en enkel te scrollen op het klikken van buttons. De buttons zullen altijd zichtbaar zijn in het scherm en scrollen altijd de hoogte van het scherm. 

Voor de knoppen heb ik 1 component gemaakt waar als props de scrollrichting wordt meegegeven. In het css bestand kan ik de beide knoppen op een aparte positie zetten. 
```js
<ScrollButton scrollDirection={1} />
<ScrollButton scrollDirection={2} />
```
```js
 return (
        <>
            {scrollDirection === 1 && <button className="scroll-button up" onClick={handleScrollButtonUp}>Up!</button>}
            {scrollDirection === 2 && <button className="scroll-button down" onClick={handleScrollButtonDown}>Next!</button>}
        </>
    )
```
