### Controller render method<br>
&nbsp;&nbsp;&nbsp;&nbsp;/** @var IMyComponentFactory @inject */<br>
&nbsp;&nbsp;&nbsp;&nbsp;public $myComponentFactory;<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function renderDefault(): void {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$props = ['myComponent' => $this->myComponentFactory->create()->build()];<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->template->props = json_encode($props)<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
### Latte file<br>
<div id='MyPresenter' props={$props}></div><br>
<script src='/assets/js/MyPresenter.js' type='text/javascript'></script><br>