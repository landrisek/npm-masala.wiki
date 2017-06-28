**NetteBuilder:alternate**
You can use alternate method to replace value if fetched value is null or modify it with callback.<br>
$this->grid->select(['column'=>'column','alternate'=>'alternate@hidden')<br>
&nbsp;&nbsp;&nbsp;&nbsp;->alternate('column'=>'alternate')<br>
&nbsp;&nbsp;&nbsp;&nbsp;->callback('column'=> function($value) { return $value / 2; }<br>
