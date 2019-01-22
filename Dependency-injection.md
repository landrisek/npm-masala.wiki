### Controller<br>
&nbsp;&nbsp;&nbsp;&nbsp;/** @var IMyComponentFactory @inject */<br>
&nbsp;&nbsp;&nbsp;&nbsp;public $myComponentFactory;<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function renderDefault(): void {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->template->props = json_encode([<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'myComponent' => $this->myComponentFactory->create()->build(),<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'myProp' => 'myValue']);<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
### Latte file<br>
<div id='MyPresenter' props={$props}></div><br>
<script src='/assets/js/MyPresenter.js' type='text/javascript'></script><br>