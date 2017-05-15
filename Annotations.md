### Explanations<br>
**Annotations are used within array of columns passed as argument in $this->grid->select($columns) method OR as comment in MySQL columns:**<br>
Key of array is alias use in SQL as "...FROM table.column AS `alias`..."<br>
and also as first argument for \Nette\Localization\Itranslator::translate method<br>
$this->grid->table('table')<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->select('alias'=>'table.column@annotation')<br>
### Available annotations<br>
table.column@Api:Demo' => not show column in all actions of ApiModule\DemoPresenter',<br>
@Api:Demo:default' => 'not show column in default action of ApiModule\DemoPresenter',<br>
@cke3 => 'enable CKEditor 3 instead of CKEditor 4<br>
@disable' => 'render but disable to edit column in EditForm<br>
@date' => 'add datetimepicker in EditForm or FilterForm<br>
@enum' => 'create select filter from enum values<br>
@fetch' => 'set first available default value in filter<br>
@filter' => 'use selectbox as filter<br>
@image' => 'render as image tag with column content in src attribute<br>
@hidden' => 'does not render nor select column from table<br>
'table.column1,table.column2@merge' => merge given columns to one <br>
@multi' => 'create multiselect from table column<br>
@multiupload' => '->addMultipleUpload<br>
@onchange' => '->setAttribute("onchange", "submit()"<br>
@select' => 'create select box in grid<br>
@select:child_row' => 'create select box in grid and reset child row onchange<br>
@join:table.column' => 'join table same name as presenter action and column demo on annoted column<br>
@unrender' => 'select column for filtering and where clause but not render in grid<br>
@upload' => '->addUpload<br>
@url=Module:Presenter:action' => 'add presenter action using alias column AS url_id as parameters<br>
@style' => 'include cell content as css style<br>
@svg' => 'render cell content as coordinates in json for svg polyline']<br>
@text' => 'render text input<br>
@textarea' => 'rendet textarea input<br>
@unedit' => 'does not render column in MasalaForm<br>
@unfilter' => 'does not render filter for given column<br>
