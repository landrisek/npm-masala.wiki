**IBuilder::update**<br>
Update method use one argument as callback.<br>
**Mock filter by NULL in select statement**<br>
In case you need independent filter process in Masala\IFetch:<br>
$this->grid->table('table')
&nbsp;&nbsp;&nbsp;&nbsp;->select('alias'=>null)<br>
&nbsp;&nbsp;&nbsp;&nbsp;->select('alias'=>'@annotation')<br>