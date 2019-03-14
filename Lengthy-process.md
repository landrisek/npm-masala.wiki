## Export in PHP<br>
final class MyComponent extends \Masala\IBuilderFactory implements IMyComponentFactory {<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function handleExport(): void {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->state();<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;foreach($this->database->query($this->query, ...$this->arguments)->fetchAll() as $row) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...application logic...<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->state->_paginator->current++;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if($this->state->_paginator->current > $this->state->_paginator->last) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...application logic for last page...<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->presenter->sendResponse(<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;new \Nette\Application\Responses\JsonResponse($this->state));<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function handleImport(): void {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->state();<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...application logic...<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->state->_paginator->current++;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->presenter->sendResponse(new JsonResponse($this->state));<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function props(): array {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;parent::props();<br>
$this->prop('download', ['label' => $this->translatorRepository->translate('For download export of translation click here.')])<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->prop('export', ['label' => 'myLabel','link' => $this->link('export'),<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->prop('import', ['label' => 'myLabel','link' => $this->link('import'),<br>
->prop('upload', ['label' => $this->translatorRepository->translate('Drop your file for import here or double click to select file on disk.')])
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return $this->props;<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
}<br>
## Export in javascript<br>
{this.Upload(this.props.data.upload, this.state.upload)}<br>
{this.ProgressBar(this.props.data.export, this.state.export)}<br>
{this.ProgressBarButton(this.props.data.export)}<br>
{this.ProgressBarButton(this.props.data.import)}<br>
{this.Download(this.props.data.download, this.state.download)}<br/>