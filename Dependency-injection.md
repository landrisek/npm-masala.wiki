### Inject builder in controller [nette 3.0](https://github.com/nette/nette)<br>
final class MyPresenter {<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function injectBuilder(IBuilderFactory $builderFactory): void {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->addComponent($builderFactory->create(), 'builder');<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
}<br>