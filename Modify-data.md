**IBuilder::build**<br>
You can replace value in rows with defining your own service implements Masala\IBuild interface.<br> 
$build = new IBuild();<br>
$this->grid->select(['column'=>'column','alternate'=>'alternate@hidden')<br>
&nbsp;&nbsp;&nbsp;&nbsp;->build($build)<br>
**IBuilder::fetch**<br>
You can modify final data including styles with callback. In callback is passed IBuilder and row data in array format. No other data is allowed. It is considered for best practice to type callback parameters for future DI implementation in Masala<br>
**IBuilder::update**<br>
