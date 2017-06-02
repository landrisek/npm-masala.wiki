In php you need your nette component to extend Masala\ReactForm<br>
In react you need your react component to extend file in [Form.jsx on github](https://github.com/landrisek/Masala/blob/master/react/Form.jsx)<br>
$form = new ReactForm();<br>
$form->addProgressBar('submitId-progress');<br>
$form->addSubmit('submitId','onClick'=>'start');<br>
Added progressbar would be bind to Masala:handlePrepare(), Masala:handleRun(), Masala:handleDone() or running this.run(data, progressBarId) method in Form.jsx can be overloaded in react child component<br>
