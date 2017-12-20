**Add graph**<br>
$graph = new MyGraph implements Masala\IGraph;<br>
$this->builder->graph($graph);<br>
**IChart::chart**<br>
Should return one dimensional array with keys and values for standard 2D chart. If optional key "position" is provided, it is used for computing position of graph according to given column in [select statement](https://github.com/landrisek/Masala/wiki/Select-statement). <br>