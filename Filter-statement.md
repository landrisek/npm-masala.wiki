## IFilter::filter
You can replace options in select input of FilterForm by defining your own service implements Masala\IFilter interface.<br>
final class MyFilter implements [\Masala\IFilter]<br>(https://github.com/landrisek/Masala/blob/master/interfaces/IFilter.php) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;...<br>
}<br>
$filter = new MyFilter(); <br>
$this->build = new IBuild();<br>
$this->grid->filter($this->filter);<br>