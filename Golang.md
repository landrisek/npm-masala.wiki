For golang demo version see demo.go<br>
In controller:<br>
/** @var IBuilder @inject */<br>
public $grid;<br>
public function actionConsole {
&nbsp;&nbsp;&nbsp;&nbsp;$this->identity = new Identity(86, null, ['settings' => '[]']);<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->grid = $this->myRepository->getMyBuilder();<br>
}