You can create your own react form using all advantage of validators and asynchronous javascript rerendering only for specific component by extending [ReactForm](https://github.com/landrisek/Masala/blob/master/components/ReactForm.php): <br>
final class MyForm extends Masala\ReactForm {<br>
public function __construct(string $assets, Nette\Http\IRequest $request) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;parent::__construct($assets . '/js/GeneralForm.js', 'generalForm', $request);<br>
}


