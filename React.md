Web Dev Simplified vind ik een prettige bron om bij te beginnen bij nieuwe onderwerpen.
https://www.youtube.com/watch?v=hQAHSlTtcmY&t=693s

```npx create-react-app .``` - Creer een react applicatie in de folder waar je in werkt
ES7 React VSCode extention, om meteen objecten te creeren in nieuwe bestanden.


* React gebruikt PascalCase
* variables gebruik je in de jsx met { } 
* Een component kun je aanroepen door een html tag met de naam hiervan ```<Todolist />``` 
* Je kunt in javascript maar 1 item returnen. Om meerdere elementen te returnen kun je deze in een leeg html element wrappen.
* Probs kun je meegeven aan de app call, op eenzelfde manier als een html attribute, deze kun je in app raadplegen door deze als parameter mee te geven.
```js
<Todolist todos={todos} toggleTodo={toggleTodo} />
``` 
Hier worden alle todos en de toggleTodo functie meegegeven als  props. 

```js
export default function Todolist({ todos, toggleTodo }) {
    return (
        todos.map(todo => {
            return <Todo key={todo.id} todo={todo} toggleTodo={toggleTodo} />
        })
    )
}
```
Vervolgens worden deze als parameters gebruikt in de functie, en worden ze weer alss props meegegeven aan een enkele todo. 
```js
export default function Todo({ todo, toggleTodo }) {

    function handleTodoClick() {
        toggleTodo(todo.id)
    }
    return (
        <div>
            <label>
                <input type='checkbox' checked={todo.complete} onChange={handleTodoClick} />
                {todo.name}
            </label>
        </div>
    )
}
```
Todo krijgt deze weer mee als parameters, en kan deze gebruiken om de todo in de lijst te printen. De todolist mapt hier over alle todo's, en voor iedere todo rendert hij een enkel todo component. in dit todo element render je gewoon de html die je wilt tonen, met in dit geval de checked value en de handleTodoClick functie op een onchange event. de functie callt vervolgens toggleTodo met het ID van de todo, waardoor de toggleTodo functie weet welke todo er afgevinkt moet worden. 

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


Doormiddel van de tutorial heb ik een todoList gemaakt als testApp: https://github.com/SamSlotemaker/frontend-applications/tree/main/testapp/src


