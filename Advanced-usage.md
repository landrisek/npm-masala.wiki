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
Simply add actions.json file in valid json format to template folder of used presenter<br>
{define row-actions}<br>
&nbsp;&nbsp;&nbsp;&nbsp;{"0":{"action":"variants", "parameters":{"feed":"feed"}, "label":"images of variants", "class":"fa-hover fa fa-file-image-o"},
"1":{"action":"products", "parameters":{"feed":"feed"}, "label":"texts of products", "class":"fa-hover fa fa-file-text-o"},
"2":{"action":"listing", "parameters":{"feed":"feed"}, "label":"to list", "class":"fa-hover fa fa-list"}}<br>
User bootstrap class for icon display and class "hide" for not display any action.<br>
### Redraw only given row<br>
Put inside row-actions block:<br>
{define row-actions}<br>
<a href="javascript:;" onclick="handleRedraw({'offset':{$offset}})">update</a><br>
{/define}<br>
### Slider<br>
Use third argument in IBuilder::where method to create min and max range filter (data or numeric):<br>
$this->grid->where('column >', 10, 20);<br>
### Annotations<br>
Annotation in select statemnt of colum comments are very powerfull and effective functionality which can change Masala datagrid without touching your code just by configuring through. See for more.