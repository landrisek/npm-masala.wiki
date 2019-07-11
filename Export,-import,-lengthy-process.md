{this.Upload(this.props.data.upload, this.state.upload)}<br>
{this.ProgressBar(this.props.data.export, this.state.export)}<br>
{this.Button(this.props.data.export)}<br>
{this.Download(this.props.data.download, this.state.download)}<br/>
OnClickButton(props, state) {<br/>
&nbsp;&nbsp;&nbsp;&nbsp;if(parseInt(state._paginator.last) >= parseInt(state._paginator.current)) {<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;state[props.id] = state._paginator.current / (state._paginator.last / 100)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;this.setState(state)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;this.reload()<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;this.onClickButton(props)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;} else {<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;state._paginator.current = 1<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;state[props.id] = 0<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;delete state._clicked[props.id]<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/** application logic for last page **/<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;this.setState(state)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;this.reload()<br/>
&nbsp;&nbsp;&nbsp;&nbsp;}<br/>
}<br/>