Na de scatterplot wil ik gebruikers een mogelijkheid geven om steden apart met elkaar te vergelijken.

Dit wil ik doen met een klein formulier waar gebruikers zelf steden kunnen kiezen en deze met elkaar vergelijken.

In react genereer ik een dynamisch formulier dat ingevuld wordt met alle steden uit de array
```js
 <form>
                    <select ref={selectCityRef}>
                        {sortedByCityNames.map(item => {
                            return <option key={item.city} value={item.city}>{item.city}</option>
                        }
                        )}
                    </select>

                    <button type="button" onClick={handleAddCity}>Add</button>
                    <button type="button" onClick={clearList}>Clear</button>
                </form>
```

Wanneer er een knop toegevoegd word, wordt de handleAddCity uitgevoerd, een functie die de logica regelt voor het toevoegen van een barchart:
```js
 function handleAddCity() {
        const city = selectCityRef.current.value
        // const cityObject = verkoopPunten.find(item => city === item.city)
        const cityObject = formatCityData(verkoopPunten, city)
        const cityObject2 = {
            city: city,
            data: cityObject
        }
        setCities(
            [...cities, cityObject2]
        )
```

Het object van de stad wordt opgehaald uit de totale array en op een juist manier geformatteerd. Daarna wordt deze toegevoegd aan de huidige state van de cities. Wanneer de cities state verandert wordt het component opnieuw gerenderd met de veranderde data. 

```js
 {cities.map(item => {
                        return <City key={item.city} cityObject={item} maxValue={maxValue} />
                    })}
```
Hierdoor wordt er opnieuw gemapt over de cities en wordt er voor de nieuwe stad een <City> component toegevoegd.

Het city component bestaat hier uit de barchart. 
De barchart kun je hier vinden: 
https://github.com/SamSlotemaker/frontend-applications/wiki/D3-en-React#d3-barchart-met-react

Het verwijderen van alle barcharts kun je simpelweg doen door de state leeg te maken, hiervoor heb ik een knop gemaakt die een functie triggert:
```js
function clearList() {
        setCities([])
        setmaxValue(0)
    }
```