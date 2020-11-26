Om te kijken of ik de basis begrijp wil ik nu data gaan fechten uit een API, deze handelen, en vervolgens printen op de pagina. Ik denk dat dit een goede manier is om te testen of ik begrijp wat de bedoeling is.

## Fechten
Het fetchen van de data gebeurt op eenzelfde manier als voorheen. Je fetcht een bepaalde URL, waarmee je een response terug krijgt.
De response is een promise, die je kunt omzetten naar JSON. 

```js
export default async function getData(url) {
    const result = await fetch(url)
    const resultJSON = await result.json()
    return resultJSON
}
```
getData is een asynchronous function die een promise returned bestaande uit de api json. 
```js
//fechting data on loading page
  useEffect(() => {
    getData(cityAveragesURL).then(result => {
      cleanAverages(result)
      setcityAverages(result)

    })
    getData(geoVerkoopPuntenURL).then(result => {
      setVerkoopPunten(result)
    })
  }, [])
```
In mijn app wacht ik tot deze promise geresolved is, en zodra dit het geval is wordt de state van mijn applicatie geset. Dit zorgt er voor dat mijn applicatie kan laden, en zichzelf update wanneer de data beschikbaar wordt.
Bij het renderen van mijn component check ik eerst of de variabele beschikbaar is, oftewel: render mijn charts pas wanneer dit mogelijk is.
```js
{cityAverages && <CirclePlot cityAverages={cityAverages} node={root} width={width - 100} height={heigth - 50} />}
{cityAverages && verkoopPunten && <Cities cityAverages={cityAverages} verkoopPunten={verkoopPunten} />}
```



 