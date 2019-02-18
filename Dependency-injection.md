### PHP Controller<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function injectMyComponent(IMyComponentFactory $myComponentFactory): void {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->addComponent($myComponentFactory->create()->setup(), 'myComponent');<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function renderDefault(): void {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->template->props = json_encode([<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'myComponent' => $this['myComponent']->props(),<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'myProp' => 'myValue']);<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
### Javascript<br>
import Presenter from '../node_modules/masala/controllers/Presenter.jsx'<br>
import React from 'react'<br>
import ReactDOM from 'react-dom'<br>
import MyComponent from './MyComponent.jsx'<br>

export default class MyPresenter extends Presenter {<br>
    constructor(props) {<br>
        super(props)<br>
        this.state = {menu1:false,menu2:false}<br>
        this.state[window.location.hash.replace(/#/, '')] = true<br>
    }<br>
    header() {<br>
        if(this.props.data.permission) {<br>
            return <div className={'navbar navbar-default'}><br>
                <div className={'container'}><br>
                    <div className={'navbar-collapse collapse'}><br>
                        <ul className={'nav navbar-nav'}><br>
                            <li className={this.state.suppliers ? 'active' : ''}><br>
                                <a id={'menu1'} onClick={this.show.bind(this)}>{this.props.data.menu1} </a><br>
                            </li><br>
                            <li></li><br>
                            <li className={this.state.menu2 ? 'active' : ''}><br>
                                <a id={'menu2'} onClick={this.show.bind(this)}>{this.props.data.menu2}</a>
                            </li><br>
                            <li></li><br>
                        </ul><br>
                    </div><br>
                </div><br>
            </div><br>
        }<br>
    }<br>
    render() {<br>
        return (<div><br>
            {this.header()}<br>
            <div className={'cleaner'}></div><br>
                <div style={{display:this.state.menu1 ? 'block' : 'none'}}><MyComponent data={this.Build(this.props.data.myData)} /></div><br>
                <div style={{display:this.state.menu2 ? 'block' : 'none'}}><MyComponent data={this.Build(this.props.data.myOtherData)} /></div><br>
            </div>)<br>
    }<br>
    show(event) {<br>
        event.preventDefault()<br>
        var state = {menu1:false,menu2:false}<br>
        state[event.target.id] = true<br>
        window.history.pushState('', 'title', window.location.href.replace(/#.*/, '') + '#' + event.target.id)<br>
        this.setState(state)<br>
    }<br>
}<br>
var id = 'MyPresenter'<br>
var presenter = document.getElementById(id)<br>
ReactDOM.render(<MyPresenter data={JSON.parse(presenter.getAttribute('props'))} state={id} />, presenter)<br>
### Latte file<br>
<div id='MyPresenter' props={$props}></div><br>
<script src='/assets/js/MyPresenter.js' type='text/javascript'></script><br>