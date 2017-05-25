### IBuilder in repository class<br>
You can add grid dependency in model and define all necessary sources and clauses directly in your repository<br>
public function __construct(\Masala\IBuilder $grid) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->grid = $grid<br>
}<br>
/** @return \Masala\IBuilder */<br>
public function getGrid($value) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;return $this->grid->table($this->getSource())<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->where('column', $value);<br>
}<br>
In this way you can have queries outside of presenters and keep your code clean.<br>
### Using more grids on same page<br>
**Action method in presenter:**<br>
public **actionDefault()** {<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->grid->table($table)<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->anotherGrid->cloned()->table($table)<br>
}<br>
**Create component method:**<br>
protected function createComponentAnotherMasala() {<br>
&nbsp;&nbsp;&nbsp;&nbsp;return $this->MasalaFactory->cloned()->create()<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->setGrid($this->anotherGrid);<br>
}<br>
### Custom action method<br>
Simply add actions.json file in valid json format to template folder of used presenter and used key of json as **optional** paramaters:<br>
&nbsp;&nbsp;&nbsp;&nbsp;{"0":{"presenter":"App:Default","action":"default", "parameters":{"keyInUrl":"keyInRow"}, "label":"myCustomLabel", "class":"fa-hover fa fa-edit"},<br>
&nbsp;&nbsp;&nbsp;&nbsp;"1":{"action":"default", "label":"myCustomLabel", "class":"fa-hover fa fa-file-text-o"},<br>
&nbsp;&nbsp;&nbsp;&nbsp;"2":{"url":"columnHoldingUrl","label":"myCustomLabel"}}<br>
&nbsp;&nbsp;&nbsp;&nbsp;"3":{"class":"hide"}}<br>
Use [bootstrap default icons](http://fontawesome.io/icons/) for icon display and class "hide" for not display any action.<br>
### Slider<br>
Use third argument in IBuilder::where method to create min and max range filter (data or numeric):<br>
$this->grid->where('column >', 10, 20);<br>
### Annotations<br>
Annotation in select statemnt of colum comments are very powerfull and effective functionality which can change Masala datagrid without touching your code just by configuring through. See for more.