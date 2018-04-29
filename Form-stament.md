You can create your own react form using all advantage of validators and asynchronous javascript rerendering only for specific component by extending [ReactForm](https://github.com/landrisek/Masala/blob/master/components/ReactForm.php): <br>
## With your own react component:<br>
final class MyForm extends Masala\ReactForm {<br>
public function __construct(string $assets, \Masala\IBuilder $builder, \Nette\Http\IRequest $request) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;parent::__construct($myAssets . '/MyForm.js', null, $request);<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->builder = $builder;<br>
}<br>
or:<br>
public function __construct(string $assets, Nette\Http\IRequest $request) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;parent::__construct($myAssets . '/MyForm.js', 'myId', $request);<br>
}<br>
## Without your own react component (only php):<br>
final class MyForm extends Masala\ReactForm {<br>
public function __construct(string $assets, Nette\Http\IRequest $request) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;parent::__construct($masalaAssets . '/js/GeneralForm.js', 'generalForm', $request);<br>
}<br>
public function handleValidate(): void {<br>
$values = $this->builder->getPost('row');
...(validation logic)...<br>
}<br>
public function handleSubmit(): void {<br>
...(validation logic)...<br>
}<br>



