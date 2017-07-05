**Default descending order**: $this->grid->order('column'=>'DESC');<br>
**Default ascending order**: $this->grid->order('column'=>'ASC');<br>
**Multicolumn default order**: $this->grid->order('column1'=>'DESC', 'column2'=>'ASC');<br>
**Append rows**: $this->grid->implode('original piece of query','new piece of query');<br>
$this->grid->implode('column','value for implode');<br>
**Style rows:** $this->grid->onBuild('column', function (IBuilder $builder, array $row) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;if(...) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$row['style'] = ['color'=>'red']; <br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;return $row; })<br>
**Style cell:** $this->grid->onBuild('column', function (IBuilder $builder, array $row) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;$row['column']['Attributes']['style'] = ['color'=>'red']; <br>
&nbsp;&nbsp;&nbsp;&nbsp;return $row; })<br>
**Html in cell:** $this->grid->onBuild('column', function (IBuilder $builder, array $row) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;$row['column'] = ['Attributes'=>['href'=>'myUrl/?id='.$row['id']],<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'Label' => $row['column'],<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'Tag' => 'a'];<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;return $row; })<br>
&nbsp;&nbsp;&nbsp;&nbsp;->onBuild('column2', function (IBuilder $builder, array $row) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$row['column'] = ['Attributes'=>['value'=>$row['column']],<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'Tag' => 'input'];<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return $row; })<br>
