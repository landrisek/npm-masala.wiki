# Javascript<br>
Row in grid:<br>
Row(key, state) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;return `<`tr key={'row-' + key}`>`<br>
&nbsp;&nbsp;&nbsp;&nbsp;`<`td key={'grid-col-id'}`>`{state.shopio_products_id}`<`/td`>`<br>
&nbsp;&nbsp;&nbsp;&nbsp;`<`td key={'grid-col-name'}`>`{state.name}`<`/td`>`<br>
&nbsp;&nbsp;&nbsp;&nbsp;`<`td key={'grid-col-perex'} title={state.perex}>{state.perex ? state.perex.slice(0, 30) + '...' : ''}`<`/td`>`
&nbsp;&nbsp;&nbsp;&nbsp;`<`td key={'grid-col-text'} title={state.text}`>`{state.text ? state.text.slice(0, 30) + '...' : ''}`<`/td`>`<br>
&nbsp;&nbsp;&nbsp;&nbsp;`<`td key={'grid-col-edit'}>{this.Icon({id:key})}`<`/td`>`<br>
&nbsp;&nbsp;&nbsp;&nbsp;`<`/tr`>`<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>