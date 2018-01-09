### Export<br>
Define your **own ExportService implementing Masala\IExportService** and pass it as parameter to export method:<br>
/** @var MyExportService @inject */<br>
&nbsp;&nbsp;&nbsp;&nbsp;public $exportService;<br>
public **actionDefault**($value) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->grid->table('table')<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->export($exportService);<br>
}<br>
or pass boolean to use default Masala\ExportService:<br>
public **actionDefault**($value) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->grid->table('table')<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->export(true);<br>
}<br>
to exclude column from export use @hidden,@unrender or @unexport annotation in [select statment](https://github.com/landrisek/Masala/wiki/Select-statement):<br>
->select(['column' => 'table.column@unexport'])<br>
### Import<br>
Define your **own ImportService implementing Masala\IImportService** and pass it as parameter to export method:<br>
/** @var MyImportService @inject */<br>
&nbsp;&nbsp;&nbsp;&nbsp;public $importService;<br>
public **actionDefault**($value) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->grid->table('table')<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->import($importService);<br>
}<br>
### Images<br>
final class MyService implements Masala\IImport {<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function save(array $response): void {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;file_put_contents($this->path . $response['_name'],<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;base64_decode(preg_replace('#^data:image/\w+;base64,#i', '', $response['_file'])));<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
}<br>
### Csv<br>
final class MyService implements Masala\IImport {<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function save(array $response): void {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;file_put_contents($this->path . $response['_name'],<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$response['_file']);<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
}<br>