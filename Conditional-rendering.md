Je kunt in React de vinalla javascript gebruiken om bepaalde elementen te returnen onder bepaalde voorwaarden:

```js
function Greeting(props) {
  const isLoggedIn = props.isLoggedIn;
  if (isLoggedIn) {
    return <UserGreeting />;
  }
  return <GuestGreeting />;
}

ReactDOM.render(
  // Try changing to isLoggedIn={true}:
  <Greeting isLoggedIn={false} />,
  document.getElementById('root')
);
```

in dit voorbeeld wordt er een ander greeting component gereturned onder de voorwaarde dat de gebruiker is ingelogd. Dit is ideaal in dit soort apps, ook om bijvoorbeeld een login/logout button te tonen. 
Je kunt expressions ook inline schrijven met de && operator, een voorbeeld hiervan is:
```js
return {unreadMessages.length > 0 &&
        <h2>
          You have {unreadMessages.length} unread messages.
        </h2>
      }
```
Als unreaadMessages.lenght hier niet groter is dan 0, is het volledige statement false. 
Om een voorbeeld te geven in mijn eigen test app:

```js 
return (
        <div>
            <label>
                <input type='checkbox' checked={todo.complete} onChange={handleTodoClick} />
                {todo.name}
            </label>
            {todo.complete && <h2>Deze todo is compleet</h2>}
        </div>
    )
```
Wanneer de todo afgevinkt is, is todo.complete true, doordat todo.complete true is zal de inline If  ook true zijn, en wordt de h2 gerendeert op de pagina.
