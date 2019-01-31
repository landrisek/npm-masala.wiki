import Control from 'node_modules/masala/components/Control.jsx'<br>
import React, {Component} from 'react'<br>
<br>
export default class MyComponent extends Control {<br>
&nbsp;&nbsp;&nbsp;&nbsp;constructor(props){<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;super(props)<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;onCheck(state) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return {myId:{myOtherId:state}}// modify state on change of checkbo<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;onEdit(state) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return {myId:{myOtherId:state}}// modify state on change of wysiwyg editor<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;onFetch() {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;this.setState({myId:myValue})// modify state on fetch handler with initialization state on componentDidMount<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>