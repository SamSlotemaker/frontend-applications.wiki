## Hooks
`What is a Hook? A Hook is a special function that lets you “hook into” React features.`

### useSate()
React gebruikt states, die je kunt importeren met { useState } uit react. Hiermee importeer je useState(). Wanneer de state verandeerd, rendered de applicatie opnieuw
```js 
const [todos, setTodos] = useState([])
```
UseState() begint hier met een lege array, omdat de todoList leeg is wanneer de pagina wordt gerendered. 
useState maakt hier ook gebruik van object destructuring (https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)
useState returns 2 waardes, de state van de applicatie en een functie die de state update. met object destructuring kun je deze in 2 variabeles opslaan

### useRef()
UseRef kan gebruikt worden om values te halen uit html elementen. Je zet een ref op bijvoorbeeld de input ```<input ref={todoNameRef} type='text' />```
en kan deze in een event function raadplegen met ```  const todoNameRef = useRef()```
### useEffect()
use effect krijg een function en een array. De function wordt uitgevoerd iedere keer dat de array veranderd. hiermee kun je bijvoorbeeld items opslaan elke keer dat de array van items veranderd. En kun je met een andere useEffect() de items weer ophalen bij het laden van de pagina door een empty array mee te geven.

```js

  useEffect(() => {
    const storedTodos = JSON.parse(localStorage.getItem(LOCAL_STORAGE_KEY))
    if (storedTodos) {
      setTodos(storedTodos)
    }
  }, [])
```

```js
  useEffect(() => {
    localStorage.setItem(LOCAL_STORAGE_KEY, JSON.stringify(todos))
  }, [todos])
```

Hook rules: 
* Only Call Hooks at the Top Level
* Only Call Hooks from React Functions