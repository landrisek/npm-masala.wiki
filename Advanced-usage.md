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
In this way you can keep queries outside of presenters and keep your code clean.<br>
