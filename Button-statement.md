**Add Button**<br>
$mymyButton = new MyButtons implements Masala\IButton;<br>
$this->builder->button($myButton);<br>
**IButton::getButtons**<br>
Should return array wiht component values, Masala will run action MyListener:push on given button.<br>
**IButton::push**<br>
Will be run on given button. Return array with keys _rows, pages_ and optional _message_. Pages will be added to current sum of pages for pagination without running query if number of items matching filter decrease if given with minus (usually because it was moved to another grid / removed) or increase if given as positive integer or float number. If message is given, it will not proceed and return only alert message.<br>
**Examples**<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function getButtons(): array {<br>
&nbsp;&nbsp;&nbsp;&nbsp;return ['submit' => ['class' => 'btn btn-default',<br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'label' => $this->translatorModel->translate('approve choice'),<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'width' => '0']];<br>
}<br>