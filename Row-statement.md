### Statup controller method<br>
&nbsp;&nbsp;&nbsp;&nbsp;/** @var IBuilder */<br>
&nbsp;&nbsp;&nbsp;&nbsp;public $row;<br>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;/** @var IBuilder @inject */<br>
&nbsp;&nbsp;&nbsp;&nbsp;public $grid;<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->row = $this->grid->copy();<br>
### Action controller method<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->row->table('myTable')->where('column', $value);<br>
### Create component method<br>
&nbsp;&nbsp;&nbsp;&nbsp;protected function createComponentMasala(): IMasalaFactory {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return $this->masalaFactory->create()<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->setGrid($this->grid)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->setRow($this->row);<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>