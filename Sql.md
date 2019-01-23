### MyComponent setup method<br>
Pagination are given by limit mehtod in IFactoryBuilder<br>
final class MyComponent extends Masala\SqlBuilder {<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function setup(): array {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$myPagination = 20;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return $this->table('myTable') // define source **table**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->select('myColumn', 'myLabel') // define **table column** and its **label**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->where('column', 'value') // define **is equal** statement<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->where('column !=', 'value') // define **is not equal** statement<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->where('column >', 'value') // define **is greater** statement<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->where('column >=', 'value') // define **is greater or equal** statement<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->where('column <', 'value') // define **is lower** statement<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->where('column <=', 'value') // define **is lower or equal** statement<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->limit($myPagination) // define **pagination**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->props(); // return props of myComponent for your controller<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
}<br>