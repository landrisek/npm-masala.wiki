**Default descending order**: $this->grid->order('column'=>'DESC');<br>
**Default ascending order**: $this->grid->order('column'=>'ASC');<br>
**Multicolumn default order**: $this->grid->order('column1'=>'DESC', 'column2'=>'ASC');<br>
**Append rows**: $this->grid->implode('original piece of query','new piece of query','styles in array format for appended rows');<br>
$this->grid->implode(['column'=>'old value'],['column','new value'],'styles in array format');<br>