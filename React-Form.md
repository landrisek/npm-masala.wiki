$form = new ReactForm();<br>
$form->addProgressBar('submitId-progress');<br>
$form->addSubmit('submitId','onClick'=>'start');<br>
Added progressbar would be bind to Masala:handleStart(), Masala:handleRun(), Masala:handleDone()<br>
