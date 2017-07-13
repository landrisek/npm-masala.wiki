In php you need your nette component to extend Masala\ReactForm<br>
In react you need your react component to extend file in [Form.jsx on github](https://github.com/landrisek/Masala/blob/master/react/Form.jsx)<br>
$form = new ReactForm();<br>
$form->addProgressBar('submitId');<br>
$form->addSubmit('submitId','onClick'=>'start');<br>
Added progressbar would be bind to Masala:handlePrepare(), Masala:handleRun(), Masala:handleDone() or running this.run(data, progressBarId) method in Form.jsx can be overloaded in react child component<br>
**Ordering**<br>
As Masala\ReactForm need to concat keys with numerics values with underscore (e.g. "_6"), Masala\IRowBuilder must treat this in update methods. This is provide in automatic test RowBuilder.phpt and depend on setting primary keys for testUser in config:<br>
**parameters:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;**mockService**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;testUser: ['primaryColumn':26]<br>
Test keep this magic under control.<br>