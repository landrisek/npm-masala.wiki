### Custom action method<br>
Simply add actions.json file in valid json format to template folder of used presenter and used key of json as **optional** paramaters:<br>
&nbsp;&nbsp;&nbsp;&nbsp;{"0":{"presenter":"App:Default","action":"default", "parameters":{"keyInUrl":"keyInRow"}, "label":"myCustomLabel", "class":"fa-hover fa fa-edit"},<br>
&nbsp;&nbsp;&nbsp;&nbsp;"1":{"action":"default", "label":"myCustomLabel", "class":"fa-hover fa fa-file-text-o"},<br>
&nbsp;&nbsp;&nbsp;&nbsp;"2":{"presenter":"Default","signal":"edit", "label":"myCustomLabel", "class":"fa-hover fa fa-file-text-o"},<br>
&nbsp;&nbsp;&nbsp;&nbsp;"3":{"signal":"edit", "label":"myCustomLabel", "class":"fa-hover fa fa-file-text-o"},<br>
&nbsp;&nbsp;&nbsp;&nbsp;"4":{"url":"columnHoldingUrl","label":"myCustomLabel"}}<br>
&nbsp;&nbsp;&nbsp;&nbsp;"5":{"class":"hide"}}<br>
JSON with key 0 shows how to define action for any controller, key 1 for current controller, key 2 for [handler](https://api.nette.org/2.4/Nette.Application.UI.ISignalReceiver.html) in controller run by ajax, key 3 for default Masala\GridHandler (edit or remove) key 4 used url as value in row defined by column, key 4 for none actions.<br>  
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