**IBuilder::onBuild**<br>
You can replace value in rows with callbacks. In callback is passed IBuilder and row data in array format. No other data is allowed. It is considered for best practice to type callback parameters for future DI implementation in Masala<br>
$this->grid->select(['column'=>'column','alternate'=>'alternate@hidden')<br>
&nbsp;&nbsp;&nbsp;&nbsp;->onBuild(function(IBuilder $builder, array $row) { if(null == $row['column']) { $row['column'] = $row['alternate']; } return $row; };)<br>
**IBuilder::onFilter**<br>
Note that callbacks modify rows **after** fetching data, so filter and sorting does not apply to this data. You have to define callback for filtering with method IBuilder::onFilter. Or you can use @unfilter for these cases. You can also achieve similar results to use modification inside SQL query.<br>
E.g.<br>
$callback = function (IBuilder $builder, array $row) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$from = new DateTime($builder->getFilter($this->transactions . '.date >='));<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$to = new DateTime($builder->getFilter($this->transactions. '.date <='));<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$row['average'] = round($row['sold'] / $from->diff($to)->format('%a'), 2);<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return $row;<br>
&nbsp;&nbsp;&nbsp;&nbsp;};<br>
can be replaced by:<br>
`date` AS table.date, SUM(fc_transactions.amount) / (SELECT DISTINC(FORMAT_DATE(table.date, "Y.m.d.") WHERE date >= `date`)<br>
However, latter mentioned would have more expensive performance. If you overwrite string value in row to array, its values will be used as properties in react component including onChange, onClick, etc. values.<br>
->onBuild('column', function(IBuilder $builder, array $row) { $row['column'] = ['value' => $row['column'], 'tag'=>'input',Attributes'=>['type' => 'text']]; return $row; })
**IBuilder::onUpdate**<br>