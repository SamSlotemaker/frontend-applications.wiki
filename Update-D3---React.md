Ik wil dat de barcharts zichzelf aanpassen, wanneer er een barchart wordt toegevoegd met een hoger domein dan het huidige domein. 

## Oplossing bedacht
De oplossing die ik bedacht had, is 1 grote array maken van alle mogelijke aantallen, hierdoor kan ik het domein altijd op het hoogst mogelijke aantal zetten.

Dit werkte niet goed genoeg, omdat normale vergelijking niet meer gedaan konden worden. De max was nu namelijk altijd +-2500, waardoor bars met 10 en 20 amper zichtbaar zijn.
De oplossing was om enkel een grote array te maken met alle waardes in de huidige state, en hier vervolgens de maximale waarde uit te berekenen.
De maximale waarde moet ik vervolgens meegeven als state, en het domein kan ik vervolgens gelijk zetten aan deze state.
De default state is 0, en wanneer de state 0 is rekent d3 de maximale waarde uit van de huidige grafiek.
Iedere keer dat er een nieuwe stad wordt toegevoegd, checkt de functie of de nieuwe maximale waarde groter is dan de huidige maximale waarde, wanneer deze waarde groter is wordt de state opnieuw geset en zullen de barcharts zichzelf updaten met het nieuwe domein. 

```js 
export function calculateMaxAantal(array) {
    const aantalArray = array.map(item => {
        return +item.aantal
    })
    return Math.max.apply(Math, aantalArray);
}
```
in deze functie wordt een array gemaakt van alle aantallen per stad en hiervan wordt het maximale aantal gereturned. 

```js
  function handleAddCity() {
    /**/
        const newMaxCityAantal = calculateMaxAantal(cityObject)
        if (maxValue < newMaxCityAantal) {
            setmaxValue(newMaxCityAantal)
        }
    }
```
Bij het toevoegen van een stad wordt de calculateMaxAantal functie aangeroepen met het object van de specifieke stad die wordt toegevoegd.
Hierna wordt het maximaleAantal van deze stad vergeleken tegen het vorige maximale aantal. Mocht deze hoger zijn, wordt het maximale aantal als state geset.

```js
    let maxDomainValue;
    if (maxValue === 0) {
        maxDomainValue = d3.max(data, d => d.aantal)
        console.log(maxDomainValue)
    }
    else {
        maxDomainValue = maxValue
    }
```
Deze code checkt of de default van maxValue nog in stand gehouden is, en wanneer dit het geval is rekent d3 de maximale waarde van het huidige dataobject uit. Nu ik dit teruglees is dit echter niet nodig, omdat de nieuwe maximale waarde sowieso hoger is dan 0, wanneer deze logica nooit bereikt wordt. Het domein kan dus sowieso al gelijk gesteld worden aan de state. 

```js
 //clear the state with the city list
    function clearList() {
        setmaxValue(0)
    }
```
Op het klikken van de clear knop wordt de state simpelweg ook weer op 0 geset, zodat deze weer kleiner is dan het eerst volgende gecheckte aantal. 