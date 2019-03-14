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
    public function handleImport(): void {<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->state();<br>
&nbsp;&nbsp;&nbsp;&nbsp;...application logic...<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->state->_paginator->current++;<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->presenter->sendResponse(new JsonResponse($this->state));<br>
    }<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function props(): array {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;parent::props();<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->props('export', ['label' => 'myLabel',<br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'link' => $this->link('export'),<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'message' => 'My message for download export']);<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->props('export', ['label' => 'myLabel',<br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'link' => $this->link('export'),<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'message' => 'My message for download export']);<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return $this->props;<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
}<br>
## Export in javascript<br>
{this.ProgressBar(this.props.data.export, this.state.export)}<br>
{this.ProgressBarButton(this.props.data.export)}<br>
{this.ProgressBarButton(this.props.data.import)}<br>