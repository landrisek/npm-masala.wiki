### Custom action method<br>
Use [build statement](https://github.com/landrisek/Masala/wiki/Build-statement) and overload __actions_ key to create custom action methods:<br>
final class MyBuild implements IBuild {<br>
&nbsp;&nbsp;&nbsp;&nbsp;private $linkGenerator;<br>
&nbsp;&nbsp;&nbsp;&nbsp;private $translatorRepository;<br>
public function __construct(Nette\Application\LinkGenerator $linkGenerator, Nette\Localization\ITranslator $translatorRepository) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->linkGenerator = $linkGenerator;<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->translatorRepository = $translatorRepository;<br>
}<br>
/** @return array */<br>
public function build(array $row) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;$row['_actions'] = ['variants' => ['Attributes' => ['className' => 'fa-hover fa fa-file-image-o',<br>
&nbsp;&nbsp;&nbsp;&nbsp;'href' => $this->linkGenerator->link('Content:Default:variants'),<br>
&nbsp;&nbsp;&nbsp;&nbsp;'title' => $this->translatorRepository->translate('variants'),<br>
&nbsp;&nbsp;&nbsp;&nbsp;'target' => '_blank'],<br>
&nbsp;&nbsp;&nbsp;&nbsp;'Label' => '',<br>
&nbsp;&nbsp;&nbsp;&nbsp;'Tag' => 'a']];<br>
&nbsp;&nbsp;&nbsp;&nbsp;return $row;<br>
}<br>
**In your controller (presenter) handler defined:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function handleUntrack() {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$data = $this->request->getPost();<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...process your data logic...<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->payload->remove = true;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->sendPayload()<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
On $this->payload->remove will remove proccessed row. On $this->payload->submit will invalidate whole grid.<br>
Use [bootstrap default icons](http://fontawesome.io/icons/) for icon display and class "hide" for not display any action.<br>
### Enable default edit action method in controller<br>
$this->grid->edit(new Masala\IEdit);<br>
or:<br>
$this->grid->edit(true);<br>
### Enable default delete action method in controller<br>
$this->grid->remove(new Masala\IRemove);<br>
### Enable default insert action method in controller<br>
$this->grid->insert(new Masala\IAdd);<br>