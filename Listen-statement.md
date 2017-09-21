**Add listener**<br>
$myListener = new MyListener implements Masala\IListener;<br>
$this->builder->listen($myListener);<br>
**IListener::getKeys**<br>
Should return array. If value is integer, Masala will run action MyListener:listen on given keycode (e.g. 13 for Enter), if value is array, to the grid will be added button which will run listen function.<br>
**IListener::listen**<br>
Will be run on given keycode or button.<br>
**Examples**<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function getKeys(): array {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return ['submit' => ['class' => 'btn btn-success',<br>,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'label'=>'listen',<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'link' => 'listen',<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'width' => '0',<br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'onClick' => 'listen'<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;]];<br>
}<br>
**Only one listener button is permited**