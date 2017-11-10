**Using in controller payloads methods**<br>
&nbsp;&nbsp;&nbsp;&nbsp;/** @var IMasalaFactory @inject */<br>
&nbsp;&nbsp;&nbsp;&nbsp;public $masalaFactory;<br>
&nbsp;&nbsp;&nbsp;&nbsp;/** @var IBuilder @inject */<br>
&nbsp;&nbsp;&nbsp;&nbsp;public $builder;<br>
&nbsp;&nbsp;&nbsp;&nbsp;/** @var IProcess @inject */<br>
&nbsp;&nbsp;&nbsp;&nbsp;public $myService;<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function actionMyAction(int $id): void {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->masalaFactory->setGrid($this->grid);<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->addComponent($this->masalaFactory, 'masala');<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->myService->run(['row' => $this->myModel->getRow($id)], $this->masalaFactory);<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->sendPayload();<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>