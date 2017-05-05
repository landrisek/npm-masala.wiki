### Export<br>
Define your **own ExportService implementing Masala\IExportService** and pass it as parameter to export method:<br>
/** @var MyExportService @inject */<br>
&nbsp;&nbsp;&nbsp;&nbsp;public $exportService;<br>
public **actionDefault**($value) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->grid->table('table')<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->export($exportService);<br>
}<br>
or pass boolean to use default Masala\ExportService:<br>