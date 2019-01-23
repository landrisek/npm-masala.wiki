**IBuilderFactory::where**<br>
First argument of where method is can be name of column alias defined in select statement and second (optional) is its value:
$this->where('column', 'value')<br>
$this->where('column !=', 'value')<br>
$this->where('column >', 'value')<br>
First argument of where method can be WHERE query.:<br>
$this->where('column > 10')<br>
Third (optional) argument can be bool or callback which decide if given where statement would be used at all:<br>
$this->where('column', 'value', !empty($value) }
$this->where('column', 'value', function($value) { return is_numeric($value) }
**Date formating**<br>
Overwrite protected constant DATE as [given in php](http://php.net/manual/en/function.date.php)<br>
final class MyComponent extends Masala\SqlBuilder implements IMyComponentFactory {<br>
&nbsp;&nbsp;&nbsp;&nbsp;/** @var string */<br>
&nbsp;&nbsp;&nbsp;&nbsp;protected const DATE = 'Y-m-d H:i:s';<br>
}<br>