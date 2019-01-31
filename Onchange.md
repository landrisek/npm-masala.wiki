import Control from 'node_modules/masala/components/Control.jsx'<br>
import React, {Component} from 'react'<br>
<br>
export default class MyComponent extends Control {<br>
&nbsp;&nbsp;&nbsp;&nbspconstructor(props){<br>
&nbsp;&nbsp;&nbsp;&nbsp&nbsp;&nbsp;&nbsp;&nbspsuper(props)<br>
&nbsp;&nbsp;&nbsp;&nbsp}<br>
&nbsp;&nbsp;&nbsp;&nbsp/** modify state on change of checkbox **/<br>
&nbsp;&nbsp;&nbsp;&nbsponCheck(state) {<br>
&nbsp;&nbsp;&nbsp;&nbsp&nbsp;&nbsp;&nbsp;&nbspreturn {myId:{myOtherId:state}}<br>
&nbsp;&nbsp;&nbsp;&nbsp}<br>
&nbsp;&nbsp;&nbsp;&nbsp/** modify state on change of wysiwyg editor **/<br>
&nbsp;&nbsp;&nbsp;&nbsponEdit(state) {<br>
&nbsp;&nbsp;&nbsp;&nbsp&nbsp;&nbsp;&nbsp;&nbspreturn {myId:{myOtherId:state}}<br>
&nbsp;&nbsp;&nbsp;&nbsp}<br>
&nbsp;&nbsp;&nbsp;&nbsp/** modify state on fetch handler with initialization state on componentDidMount **/<br>
&nbsp;&nbsp;&nbsp;&nbsponFetch() {<br>
&nbsp;&nbsp;&nbsp;&nbsp&nbsp;&nbsp;&nbsp;&nbspthis.setState({myId:myValue})<br>
&nbsp;&nbsp;&nbsp;&nbsp}<br>