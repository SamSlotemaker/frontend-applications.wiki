Web Dev Simplified vind ik een prettige bron om bij te beginnen bij nieuwe onderwerpen.
https://www.youtube.com/watch?v=hQAHSlTtcmY&t=693s

```npx create-react-app .``` - Creer een react applicatie in de folder waar je in werkt
ES7 React VSCode extention, om meteen objecten te creeren in nieuwe bestanden.


React gebruikt PascalCase
variables gebruik je in de jsx met { } 
Een component kun je aanroepen door een html tag met de naam hiervan ```<Todolist />``` 
Je kunt in javascript maar 1 item returnen. Om meerdere elementen te returnen kun je deze in een leeg html element wrappen.

React gebruikt states, die je kunt importeren met { useState } uit react. Hiermee importeer je useState(). Wanneer de state verandeerd, rendered de applicatie opnieuw
UseRef kan gebruikt worden om values te halen uit html elementen. Je zet een ref op bijvoorbeeld de input ```<input ref={todoNameRef} type='text' />```
en kan deze in een event function raadplegen met ```  const todoNameRef = useRef()```
## props
Probs kun je meegeven aan de app call, op eenzelfde manier als een html attribute, deze kun je in app raadplegen door deze als parameter mee te geven. 
