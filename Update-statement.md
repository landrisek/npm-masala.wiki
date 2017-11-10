**IBuilder::update**<br>
Update method use one argument as callback.<br>
**Mock filter by NULL in select statement**<br>
In case you need independent filter process in Masala\IFetch:<br>
$this->grid->table('table')
&nbsp;&nbsp;&nbsp;&nbsp;->select('alias'=>null)<br>
&nbsp;&nbsp;&nbsp;&nbsp;->select('alias'=>'@annotation')<br>
**Exceptions**<br>
Alias name _column_ in select statement is reservered for [update method in react Grid clas](https://github.com/landrisek/Masala/blob/master/react/Grid.jsx#L858). Accidental owewriting is secured by exception in [php class Builder](https://github.com/landrisek/Masala/blob/master/services/Builder.php#L178).
**More checkboxes in one row**<br>
Can be treated in Masala\IUpdate like this:<br>
/** @return array */<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function update(array $row) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if(false != $row[$row['column']]['Attributes']['checked']) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->myModel->update($row[$row['column']], [$row['column'] => 0]);<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$row[$row['column']]['Attributes']['checked'] = false;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;} else {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->reordersModel->updateReorder($row[$row['column']], [$row['column'] => 1]);<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$row[$row['column']]['Attributes']['checked'] = 'checked';<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return $row;<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>