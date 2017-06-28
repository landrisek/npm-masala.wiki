**NetteBuilder:alternate**
You can replace value in rows with callbacks. In callback is passed IBuilder and row data in array format. No other data is allowed. Key of callback have to exist in select statment to make clear on witch column should be callback applied. Only one callback per column is allowed. It is considered for best practice to type callback parameters for future DI implementation in Masala<br>
$callback = function(IBuilder $builder, array $row) { if(null == $row['column']) { return $row['alternate']; } else { return $row['column']; }};
$callback = function($builder, $row) { if(null == $row['column']) { return $row['alternate']; } else { return $row['column']; }};
$this->grid->select(['column'=>'column','alternate'=>'alternate@hidden')<br>
&nbsp;&nbsp;&nbsp;&nbsp;->callback('column2'=> function($value) { return $value / 2; })<br>
&nbsp;&nbsp;&nbsp;&nbsp;->callback('column'=> $callback)<br>
