Het is nu zaak om d3 te combineren met react. Dit zou niet al te ingewikkeld moeten zijn, maar gaat waarschijnlijk wel voor een paar pijnpunten zorgen.

## Scatter plot integreren
Allereerst wil ik mijn bestaande scatterplot toevoegen aan mijn react applicatie, deze is al volledig geschreven in d3 code dus dit kan enigszins vervelend zijn.
Ik heb het op devolgende manier opgelost: 

Scatterplot is een d3 component, die een section returned: 
```js
return <section ref={parent} className="svgParent">
        <InformationPopup>
            <VariableList />
        </InformationPopup>
    </section>
```
Deze section heeft een referentie, die ik met react kan raadplegen.
Op deze referentie kan ik dan vervolgens mijn d3 elementen 'appenden' met de code die ik al geschreven had. 

Het enige probleem is dat react zijn componenten opnieuw gaan  checken wanner er states veranderen. React negeert vervolgens de componenten die niet gewijzigd zijn, alleen houdt d3 hier geen rekening mee. Hierdoor werd de svg steeds opnieuw ge'append' wanneer react zijn check deed. Ik heb zelf nog een extra functie geschreven die checkt of de svg al bestaat en uit de functie returned wanneer dit het geval is. 
```js
function svgDoesExist() {
            const svgTest = d3.select('.svgParent svg');
            if (svgTest._groups[0][0]) {
                return true;
            }
        }
        if (svgDoesExist()) {
            return;
        }
```
Hierdoor wordt de overige code niet meer uitgevoerd. 

## D3 barchart met react
Curren heeft in 2020 een nieuwe cursus ontwikkeld, waar hij charts tekent doormiddel van react.
Met behulp van dit voorbeeld: https://vizhub.com/curran/b9069ad0a02c4ab5b29f0b8dcb447396
heb ik eigen barcharts getekend op de nieuwe manier van Curren.

### Belangrijkste verschil
Het belangrijkste verschil is dat je geen d3.append meer gebruikt om je elementen toe te voegen, maar je returned nu elementen op react zijn manier. 
```js 
return (
        <li>
            <svg width={width} height={height}>
                <g transform={`translate(${margin.left}, ${margin.top})`}>
                    <text className="barchart-title" x={innerWidth / 2} y={"-.71em"}>{title}</text>
                    {yScale.ticks().map(tickValue => {
                        return <g key={tickValue} transform={`translate(${0}, ${yScale(tickValue)})`}>
                            <line x2={innerWidth} stroke="lightblue" />
                            <text dy=".32em" dx="-.2em" style={{ textAnchor: "end" }}>{tickValue}</text>
                        </g>
                    })}
                    {xScale.domain().map(tickValue => {
                        return <text key={tickValue} y={innerHeight + 5} x={xScale(tickValue) + xScale.bandwidth() / 2} dy=".71em" style={{ textAnchor: "middle" }}>{tickValue}</text>

                    })}
                    {data.map((d) => <rect y={yScale(d.aantal)}
                        key={d.jaar}
                        x={xScale(d.jaar)}
                        height={innerHeight - yScale(d.aantal)}
                        width={xScale.bandwidth()}
                    />)}
                </g>
            </svg>
        </li>
```

```js 
{data.map((d) => <rect y={yScale(d.aantal)}
                        key={d.jaar}
                        x={xScale(d.jaar)}
                        height={innerHeight - yScale(d.aantal)}
                        width={xScale.bandwidth()}
                    />)}
```
Ik map hier over de data en return voor ieder datapunt een rectangle. Deze krijgt als html attributes direct zijn waardes mee.
Het grote voordeel hier, is dat react precies weet wanneer bepaalde states geupdate worden en hiermee opnieuw de barcharts kan renderen wanneer dit nodig is. Ook heb je hierdoor minder problemen die ik eerder tegenkwam. 
