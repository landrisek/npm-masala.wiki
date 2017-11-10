**IBuilder::update**<br>
Update method use one argument as callback.<br>
**Mock filter by NULL in select statement**<br>
In case you need independent filter process in Masala\IFetch:<br>
$this->grid->table('table')
&nbsp;&nbsp;&nbsp;&nbsp;->select('alias'=>null)<br>
&nbsp;&nbsp;&nbsp;&nbsp;->select('alias'=>'@annotation')<br>
**Exceptions**<br>
Alias name _column_ in select statement is reservered for [update method in react Grid clas](https://github.com/landrisek/Masala/blob/master/react/Grid.jsx#L858). Accidental owewriting is secured by exception in [php class Builder](https://github.com/landrisek/Masala/blob/master/services/Builder.php#L178)