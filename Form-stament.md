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
&nbsp;&nbsp;&nbsp;&nbsp;public function __construct(string $assets, \Nette\Http\IRequest $request, \Nette\Localization\ITranslator $translatorRepository) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;parent::__construct($masalaAssets . '/js/GeneralForm.js', 'generalForm', $request);<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->translatorRepository = $translatorRepository;<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function attached(\Nette\ComponentModel\IComponent $presenter): void {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;parent::attached($presenter);
&nbsp;&nbsp;&nbsp;&nbsp;if ($presenter instanceof \Nette\Application\IPresenter) {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->addText('email', ucfirst($this->translationsRepository->translate('email')))->addRule(\Impala\Validators::EMAIL);<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
## Overriding validation and submit methods:<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function handleValidate(): void {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$values = $this->builder->getPost('row');<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$validators = [];<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if(!is_string($values['myString'])) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$validators['myKey'] = self::NOT_STRING;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->getPresenter()->sendResponse(\Nette\Applications\Responses\JsonResponse($validators));<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function handleSubmit(): void {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$values = $this->builder->getPost('row');<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
## Google map:<br>
$this->addGoogleMap('gps', 'Gps', ['data' => ['Latitude' => $row['latitude'], 'Longitude' => $row['longitude'], 'Zoom' => 11]]);<br>

