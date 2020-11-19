Hooks maken het mogelijk om react componenten te gebruiken zonder Classes. Dit zorgt er voor dat je kunt blijven programmeren in functions, iets dat voorop staat met oog op Functional Programming in de Tech Track.

Om het verschil tussen beide componenten te tonen, gebruik ik hetzelfde voorbeeld als bij de basics:

### Class component
```js
class Car extends React.Component {
  render() {
    return <h2>Hi, I am a Car!</h2>;
  }
}
```
### Function component
```js 
function Car(props) {
  return <h2>Hi, I am also a Car!</h2>;
}
```

Persoonlijk vind ik functions fijner lezen, maar het heeft andere voordelen:

### Hooks in functions

In classes zou je props op deze manier gebruiken, doormiddel van het this statement:
```this.props.name```

Functions hebben geen .this die naar een Class verwijst, dus in functions geef je deze mee als parameter aan de functie ```(props) => props.name```

Hooks zijn een mooi voorbeeld van waarin dit fijn zou kunnen zijn:
om een state te zetten binnen de applicatie, doe je dit in classes met 
```js
this.state = {
      count: 0
    };`
this.setSate({ count: this.state.count + 1 })
``` 

In functions kun je dit op een, naar mijn mening, veel mooiere manier toepassen doormiddel van de useState() hook: 
```js
const [count, setCount] = useState(0);
setCount(count + 1)
```
useState returned 2 values, de huidige state (meegegeven de eerste keer, in dit geval 0) en een functie om de state te updaten. 
Doormiddel van destructuring zijn deze 2 values opgeslagen in count (huidige state) en setCount (update functie). 
Hierdoor kun je deze als normale variabelen raadplegen, en blijft je code erg leesbaar.
