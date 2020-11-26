Na de scatterplot wil ik gebruikers een mogelijkheid geven om steden apart met elkaar te vergelijken.

Dit wil ik doen met een klein formulier waar gebruikers zelf steden kunnen kiezen en deze met elkaar vergelijken.

In react genereer ik een dynamisch formulier dat ingevuld wordt met alle steden uit de array
```js
 <form>
                    <select ref={selectCityRef}>
                        {sortedByCityNames.map(item => {
                            return <option key={item.city} value={item.city}>{item.city}</option>
                        }
                        )}
                    </select>

                    <button type="button" onClick={handleAddCity}>Add</button>
                    <button type="button" onClick={clearList}>Clear</button>
                </form>
```