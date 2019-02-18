### PHP Controller<br>
See [example](https://github.com/landrisek/masala/blob/master/examples/MyPresenter.php)<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function injectMyComponent(IMyComponentFactory $myComponentFactory): void {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->addComponent($myComponentFactory->create()->setup(), 'myComponent');<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function renderDefault(): void {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->template->props = json_encode([<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'myComponent' => $this['myComponent']->props(),<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'myProp' => 'myValue']);<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
### Javascript<br>
See [example of controller](https://github.com/landrisek/masala/blob/master/examples/MyPresenter.jsx) and example of component[example of component](https://github.com/landrisek/masala/blob/master/examples/MyComponent.jsx)<br>
### Latte file<br>
<div id='MyPresenter' props={$props}></div><br>
<script src='/assets/js/MyPresenter.js' type='text/javascript'></script><br>