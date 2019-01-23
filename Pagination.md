### MyComponent setup method<br>
Pagination are given by limit mehtod in IFactoryBuilder<br>
final class MyComponent extends Masala\SqlBuilder {<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function setup(): array {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$myPagination = 20;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return $this->table('myTable')<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->select('myColumn', 'myLabel')<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->where('column', 'value')<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->limit($myPagination)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->props();<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
}<br>