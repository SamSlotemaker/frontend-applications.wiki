Je kunt componenten renderen in react door hun tag aan te roepen, op eenzelfde manier als een HTML tag.

Wanneer je een component binnen een ander component wil renderen, doe je dit op eenzelfde manier als normale nesting.
Allereerst dacht ik dacht je dit zou doen doormiddel van props, maar je mag components niet als props meegeven.
Ik kon mij een voorbeeld van Laurens herinneren, waarbij ik hem children zag gebruiken, dus ik ben wat gaan proberen en kwam er achter dat je components kunt nesten, en deze als 'children' kunt raadplegen op de volgende manier: 

```js
<InformationPopup>
     <VariableList />
</InformationPopup>

<InformationPopup>
     <BarchartInformation />
</InformationPopup>
```

Op deze manier kan ik de logica van informatie popup 2 keer gebruiken, maar is de inhoud van de popup in beide gevallen verschillend.
In het component ziet dat er op deze manier uit:
```js
export default function InformationPopup({ children }) {

    return (
        <div className="information-popup">
            <div onMouseEnter={removeAnimation}>i</div>
            <div>
                {children}
            </div>
        </div>
    )
}
```

children wordt hier binnen de functie meegegeven als parameter, en fungeerd als return functie die het component draagt. 
