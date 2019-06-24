### Golang Component<br>
See [example](https://github.com/landrisek/masala/blob/master/examples/MyComponent.go)
### PHP Component<br>
See [example](https://github.com/landrisek/masala/blob/master/examples/MyComponent.php)
### Javascript<br>
{this.Autocomplete(this.props.data.myAutocomplete, this.state.myAutocomplete)}<br>
{this.Checkbox(this.props.data.myCheckbox, this.state.myCheckbox)}<br>
{this.Crop(this.props.data.myCrop, this.state.myCrop}<br>
{this.Editor(this.props.data.myText, this.state.myText)} // wysiwyg editor<br>
{this.DateTimeFrom(this.props.data.myDate, this.state._where.myDate)} // filter from datetime<br>
{this.DateTimeTo(this.props.data.myDate, this.state._where.myDate)} // filter to datetime<br>
{this.Difference(this.state.originText, this.state.myText)} // difference between two texts<br>
{this.Donwload({label:'Click here to download'},'https://myLink')}<br>
{this.Icon({id:'myIconId',className:'glyphicon glyphicon-trash'}, this.state.myIcon}<br>
{this.Image(this.props.data.myImage, this.state.myImage}<br>
{this.Label(this.props.data.myLabel)}<br>
{this.Number(this.props.data.myNumber, this.state.myNumber)}<br>
{this.Message(this.props.data.myMessage, this.state.myMessage)}<br>
{this.MultiSelectFilter(this.props.data.myColumn, this.state._where.myColumn)}<br>
{this.Phone(this.props.data.phone.isPhone, this.state.phone)}<br>
{this.ProgressBar(this.props.data.export, this.state.export)}<br> // lengthy process<br>
{this.RadioList({data:{1:0,2:0,3:0},id:myId}, 1)}<br>
{this.SelectBox(this.props.data.myKey, this.state.myKey)}<br>
{this.Sort(this.props.data.mySort, this.state._order.mySort)} // sorting component<br>
{this.Submit(this.props.data.submit)}<br>
{this.Upload(this.props.data.upload, this.state.upload)}<br>
{this.Text(this.props.data.myText, this.state.myText)}<br>
{this.Toggle({id:'myToggle',on:'Toggle is on',off:'Toggle is off'}, this.state.myToggle)}<br>
{this.Warning(this.state.warning)}<br>
Do not forget to use statement this.setState({Wysiwyg:{}}) when you are using more wysiwygs and you are loading completly new sort of data, e.g. row of grid.<br>
{this.Wysiwyg({id:'myWysiwygId',label:'myLabel'}, this.state.myWysiwyg)}<br>
### Default values in javascript<br>
`<` My Component data={JSON.parse(myProps)} _where={{myColumn:myValue}}`/>`// where statement<br> 
`<` My Component data={JSON.parse(myProps)} if={myClause}`/>`// if statement<br>
render() {<br>
&nbsp;&nbsp;&nbsp;&nbsp;if(undefined == this.props.if || this.props.if) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return <div>...my html...</div><br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
}<br>