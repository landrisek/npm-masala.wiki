### Injection<br>
First inject IBuilder and IRowBuilder.<br>
/** @var \Masala\IBuilder */<br>
&nbsp;&nbsp;&nbsp;&nbsp;public $grid;<br>
/** @var \Masala\IRowBuilder */<br>
&nbsp;&nbsp;&nbsp;&nbsp;public $row;<br>
There are kinds of <strong>value objects holding your SQL or noSQL</strong> queries before fetching. Injection of grid and edit row components is following:<br>
/** @var \Masala\IMasalaFactory @inject */<br>
&nbsp;&nbsp;&nbsp;&nbsp;public $masalaFactory;<br>
/** @var \Masala\IMasalaFormFactory @inject */<br>
&nbsp;&nbsp;&nbsp;&nbsp;public $masalaFormFactory;<br>
### Presenter action method<br>
Define your **builder** (value objects) source tables, selection of columns and where clauses in presenter action method by similar way as in Nette Database:<br>
public **actionDefault**($value) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->grid->table('table')<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->where('column', $value);<br>
}<br>
As third parameter you can include **callback which if return false, then given where clause will be omited**.<br>
&nbsp;&nbsp;&nbsp;&nbsp;->where('column', $value, function($value) { return !empty($value); })<br>
**Native queries** are supported by method leftJoin / innerJoin / join which when used, it is obvious **NetteDatabase** with foreign key cannot be used:<br>
&nbsp;&nbsp;&nbsp;&nbsp;->leftJoin('table ON table.column = table2.column2')<br>
<h3>Create components</h3>
protected function **createComponentMasala()** {<br>
&nbsp;&nbsp;&nbsp;&nbsp;return $this->MasalaFactory->create()<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->setGrid($this->grid);<br>
}<br>
protected function **createComponentMasalaForm**() {<br>
&nbsp;&nbsp;&nbsp;&nbsp;return $this->masalaFormFactory->create()<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->setRow($this->row);<br>
}<br>
**Template**
Native template system for Masala is <a href="https://github.com/nette/latte" target="_blank">latte</a><br>
{control masala}<br>
{control masalaForm}<br>