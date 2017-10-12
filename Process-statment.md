**Add lengthy process**<br>
$process = new MyGraph implements Masala\IProcess;<br>
$this->builder->process($process);<br>
IProcess interface has 3 base method: prepare, run and done.<br>
**IProcess::done**<br>
Done method return array with optional values which can overwrite attributes or properties of div which will be displayed after lengthy process is finished, like its label, href or message for standard bootstrap div message.<br>
**Examples**<br>
&nbsp;&nbsp;&nbsp;&nbsp;/** @return array */<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function done(array $data, IMasalaFactory $masala) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return ['label' => $this->translatorModel->translate('Lengthy process has been finished.')];<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>