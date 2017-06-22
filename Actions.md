### Custom action method<br>
Simply add actions.json file in valid json format to template folder of used presenter and used key of json as **optional** paramaters:<br>
&nbsp;&nbsp;&nbsp;&nbsp;{"0":{"presenter":"App:Default","action":"default", "parameters":{"keyInUrl":"keyInRow"}, "label":"myCustomLabel", "class":"fa-hover fa fa-edit"},<br>
&nbsp;&nbsp;&nbsp;&nbsp;"1":{"action":"default", "label":"myCustomLabel", "class":"fa-hover fa fa-file-text-o"},<br>
&nbsp;&nbsp;&nbsp;&nbsp;"2":{"signal":"edit", "label":"myCustomLabel", "class":"fa-hover fa fa-file-text-o"},<br>
&nbsp;&nbsp;&nbsp;&nbsp;"3":{"url":"columnHoldingUrl","label":"myCustomLabel"}}<br>
&nbsp;&nbsp;&nbsp;&nbsp;"4":{"class":"hide"}}<br>
JSON with key 0 shows how to define action for any controller, key 1 for current controller, key 2 for [handler](https://api.nette.org/2.4/Nette.Application.UI.ISignalReceiver.html) of current controller run by ajax, key 3 used url as value in row defined by column, key 4 for none actions.<br>  
Use [bootstrap default icons](http://fontawesome.io/icons/) for icon display and class "hide" for not display any action.<br>