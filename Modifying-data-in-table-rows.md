**NetteBuilder:alternate**
You can replace value in rows with callbacks. In callback is passed IBuilder and row data in array format. No other data is allowed. Key of callback have to exist in select statment to make clear on witch column should be callback applied. Only one callback per column is allowed. It is considered for best practice to type callback parameters for future DI implementation in Masala<br>
$callback = function(IBuilder $builder, array $row) { if(null == $row['column']) { return $row['alternate']; } else { return $row['column']; }};
$callback = function($builder, $row) { if(null == $row['column']) { return $row['alternate']; } else { return $row['column']; }};
$this->grid->select(['column'=>'column','alternate'=>'alternate@hidden')<br>
&nbsp;&nbsp;&nbsp;&nbsp;->callback('column2'=> function($value) { return $value / 2; })<br>
&nbsp;&nbsp;&nbsp;&nbsp;->callback('column'=> $callback)<br>
Note that callbacks modify rows **after** fetching data, so filter and sorting does not aplly to this data. Thus it is recommended to use @unfilter for these cases. If you want enable filter, better practice is to use modification inside SQL query.<br>
E.g.<br>
$callback = function (IBuilder $builder, array $row) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$from = new DateTime($builder->getFilter($this->transactions . '.date >='));<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$to = new DateTime($builder->getFilter($this->transactions. '.date <='));<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$row['average'] = round($row['sold'] / $from->diff($to)->format('%a'), 2);<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return $row;<br>
&nbsp;&nbsp;&nbsp;&nbsp;};<br>
can be replaced by:<br>
`date` AS table.date, SUM(fc_transactions.amount) / (SELECT DISTINC(FORMAT_DATE(table.date, "Y.m.d.") WHERE date >= `date`)<br>
However, latter mentioned would have more expensive performance.