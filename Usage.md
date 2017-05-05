1) Injection
First inject IBuilder and IRowBuilder.<br>
/** @var \Masala\IBuilder */</br>
&nbsp;&nbsp;&nbsp;&nbsp;public $grid;</br>
/** @var \Masala\IRowBuilder */</br>
&nbsp;&nbsp;&nbsp;&nbsp;public $row;</br>
There are kinds of value objects holding your sql or noSQL queries before fetching. Injection of grid and edit row components is following:<br>
/** @var \Masala\IMasalaFactory @inject */<br>
&nbsp;&nbsp;&nbsp;&nbsp;public $masalaFactory;<br>
/** @var \Masala\IMasalaFormFactory @inject */<br>
&nbsp;&nbsp;&nbsp;&nbsp;public $masalaFormFactory;<br>
<h3>Step3: call query methods in action method:</h3>
<p>public actionDefault() { </p>
<p>&nbsp;&nbsp;&nbsp;&nbsp$this->grid->table($table)</p>
<p>}</p>