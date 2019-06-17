### PHP<br>
final class MyComponent extends \Masala\SqlBuilder implements IMyComponentFactory {<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function build(): IReordersCategoriesGridFactory {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return $this->prop('myColumn', ['data' => [ 'myButton', 'mySubmit'],
'message' => 'MyColumn is invlaid']);<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
}<br>
<br>
### Javascript<br>
Validators and others subcomponents are equal in architecture.<br>
{this.IsDateTime(this.props.data.myColumn, this.state.myColumn)}<br>
{this.IsLower(this.props.data.myColumn, this.state.myColumn)}<br>
{this.IsPhoneNumber(this.props.data.myColumn, this.state.myColumn)}<br>
{this.IsRequired(this.props.data.myColumn, this.state.myColumn)}<br>
{this.IsTrue(this.props.data.myColumn, this.state.myColumn)}<br>
{this.Button(this.props.data.myButton, this.state.myButton)}<br>
{this.Submit(this.props.data.mySubmit, this.state.mySubmit)}<br>
