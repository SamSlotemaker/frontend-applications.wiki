## Render meerdere elementen
In react kun je meerdere elementen maken uit een array. Dit kun je met array.map() doen, op een soortgelijke manier als je normaal zou doen met javascript.
```js
const listItems = numbers.map((number) =>
  <li>{number}</li>
);
```
Er wordt nu een li element gereturned voor elk nummer in de numbers array. al deze li elementen wordern opgeslagen in listItems, die je vervolgens in een ul zou kunnen renderen.
```js
<ul>{listItems}</ul>`
```
de lijst wordt hier als variabele gebruikt binnen een ul. 

## Keys
React geeft een warning wanneer je elementen aan een lijst toevoegd, omdat deze een key moeten bevatten. 
Keys zorgen er voor dat react weet welk item is veranderd, is toegevoegd of is verwijderd.

```js
  <li key={number.toString()}>
    {number}
  </li>
```
De key is in dit geval simpelweg gelijk aan het toegevoegde nummer, deze zijn in dit geval uniek.

_"Keys only make sense in the context of the surrounding array."_

**Rule of Thumb**     
Een goede regel is om altijd een key mee te geven zodra je mapt over een lijst van elementen. 

Keys worden niet doorgegeven tussen componenten, wanneer je de key nodig hebt als value zul je deze dus als een andere naam mee moeten geven. 
In JSX kun je expressions embedden doormiddel van curly braces, dus kan de bovenstaande logica zo geschreven worden:
```js
return (
    <ul>
      {numbers.map((number) =>
        <ListItem key={number.toString()}
                  value={number} />
      )}
    </ul>
  );
```
Hierdoor return je direct de ul met alle gemapte list items.
Op deze manier heb ik mijn testapp aangepast, zodat deze nu een lijst returned ipv een div met div's:
```js
<ul>{
   todos.map(todo => {
      return <Todo key={todo.id} todo={todo} toggleTodo={toggleTodo} />
   })}
</ul>
```

