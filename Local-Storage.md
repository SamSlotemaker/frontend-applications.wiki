Local storage is een vanilla JavaScript concept, waarmee je lokaal data kunt opslaan dat wordt onthouden tussen browser sessies.
Hierdoor kun je een applicatie bepaalde states laten onthouden, ookal wisselt de gebruiker van pagina, refresht deze de pagina of sluit deze de browser helemaal af. 

## item storen
In local storage kun je data opslaan doormiddel van:
```js
localStorage.setItem(KEY, item)
```
Waarbij key de key is waarin mee je items later weer kunt raadplegen en item het daadwerkelijke item is om op te slaan.
In local storage moet je strings opslaan, dit kun je doen doormiddel van `JSON.stringify()`.

## item ophalen
```js
localStorage.getItem(KEY)
```
Met getItem haal je het item van de meegegeven key weer op. Dit is op dat moment een string, dus hier kun je weer een javascript object van maken doormiddel van JSON.parse()

ik heb dit op deze manier toegepast:

```js 

    useEffect(() => {
        const cityList = JSON.parse(localStorage.getItem(CITIES_KEY))
        setCities(cityList)
    }, [])
    //add to local storage on loading page
    useEffect(() => {
        localStorage.setItem(CITIES_KEY, JSON.stringify(cities))
    }, [cities])
```
Elke keer dat de lijst met steden verandert wordt deze lijst in localStorage opgeslagen. Als de pagina geladen wordt (lege array) wordt localStorage geraadpleegd met de cities_key, en wordt de cities state geset met deze lijst van steden. 