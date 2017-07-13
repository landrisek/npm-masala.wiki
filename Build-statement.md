**IBuilder::build**<br>
You can replace value in rows with defining your own service implements Masala\IBuild interface.<br> 
$this->build = new IBuild();<br>
$this->grid->select(['column'=>'column','alternate'=>'alternate@hidden')<br>
&nbsp;&nbsp;&nbsp;&nbsp;->build($this->build)<br>
**Style rows:** IBuild::build(array $row) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;if(...) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$row['style'] = ['color'=>'red']; <br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;return $row; )<br>
**Style cell:** IBuil::build(array $row) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;$row['column']['Attributes']['style'] = ['color'=>'red']; <br>
&nbsp;&nbsp;&nbsp;&nbsp;return $row; })<br>
**Html in cell:** IBuild::build(array $row) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;$row['column'] = ['Attributes'=>['href'=>'myUrl/?id='.$row['id']],<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'Label' => $row['column'],<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'Tag' => 'a'];<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;return $row; )<br>
&nbsp;&nbsp;&nbsp;&nbsp;->onBuild('column2', function (IBuilder $builder, array $row) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$row['column'] = ['Attributes'=>['value'=>$row['column']],<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'Tag' => 'input'];<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return $row; })<br>


**IBuilder::fetch**<br>
You can modify final data including styles with callback. In callback is passed IBuilder and row data in array format. No other data is allowed. It is considered for best practice to type callback parameters for future DI implementation in Masala<br>
**IBuilder::update**<br>
