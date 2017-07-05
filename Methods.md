**Default descending order**: $this->grid->order('column'=>'DESC');<br>
**Default ascending order**: $this->grid->order('column'=>'ASC');<br>
**Multicolumn default order**: $this->grid->order('column1'=>'DESC', 'column2'=>'ASC');<br>
**Append rows**: $this->grid->implode('original piece of query','new piece of query');<br>
$this->grid->implode('column','value for implode');<br>
**Style rows:** $this->grid->onBuild('average', function (IBuilder $builder, array $row) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;if('active' == $row['status']) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$row['style'] = ['color'=>'red']; <br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;return $row; })<br>
**Style cell:** $this->grid->onBuild('average', function (IBuilder $builder, array $row) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;if('active' == $row['status']) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$row['status']['Attributes']['style'] = ['color'=>'red']; <br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;return $row; })<br>