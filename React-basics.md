Web Dev Simplified vind ik een prettige bron om bij te beginnen bij nieuwe onderwerpen.
https://www.youtube.com/watch?v=hQAHSlTtcmY&t=693s

```npx create-react-app .``` - Creer een react applicatie in de folder waar je in werkt
ES7 React VSCode extention, om meteen objecten te creeren in nieuwe bestanden.


* React gebruikt PascalCase
* variables gebruik je in de jsx met { } 
* Een component kun je aanroepen door een html tag met de naam hiervan ```<Todolist />``` 
* Je kunt in javascript maar 1 item returnen. Om meerdere elementen te returnen kun je deze in een leeg html element wrappen.
* je kunt styling doorgeven door een javascript object mee te geven aan het element ```<h1 style={mystyle}```, mystyle is hier een object met properties en values. de properties moeten als camelCase geschreven worden. Ook kun je een extern App.css bestand aanmaken, en deze importeren in je app.js ```import './App.css'``` 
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

## Opdelen in componenten
"Components are independent and reusable bits of code. They serve the same purpose as JavaScript functions, but work in isolation and returns HTML via a render function."

In bovenstaande codevoorbeelden kun je het al een beetje zien, maar react split alle componenten van sites op in kleinere componenten. Een voorbeeld hiervan zou zijn:
```js
class Car extends React.Component {
  render() {
    return <h2>Hi, I am a Car!</h2>;
  }
}
```
Dit is een class component, die html returned. 
Car bevat dus als het ware een html element. Via react kun je deze component vervolgens renderen:
```js
ReactDOM.render(<Car />, document.getElementById('root'));
```
React haalt het 'root' element op, een div element in de HTML body met een root id, waarna deze de car clas rendert. Dit gebeurt met een soortgelijke syntax als HTML. React componenten beginnen hierin altijd met een hoofdletter. 

### Andere files 
Je kunt deze componenten in andere files opsplitsen en importeren met de ES6 syntax. Stel bovenstaande Car class staat in een bestand genaamd car.js,
In car.js exporteer je deze dan met ```export default Car;``` en importeer je deze in je app.js met: ```import Car from './App.js';```

Doormiddel van de tutorial heb ik een todoList gemaakt als testApp: https://github.com/SamSlotemaker/frontend-applications/tree/main/testapp/src


