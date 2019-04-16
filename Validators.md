### PHP<br>
final class ReordersCategoriesGrid extends SqlBuilder implements IReordersCategoriesGridFactory {<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function build(): IReordersCategoriesGridFactory {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return $this->prop('myColumn', ['message' => 'MyColumn is invlaid']);<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
}<br>
<br>
### Javascript<br>
Validators and others subcomponent are equal in architecture.<br>
{this.Required(this.props.data.myColumn, this.state.myColumn)}
{this.Boolean(this.props.data.myColumn, this.state.myColumn)}<br>