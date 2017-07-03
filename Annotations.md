### Explanations<br>
**Annotations are used within array of columns passed as argument in $this->grid->select($columns) method OR as comment in MySQL columns:**<br>
Key of array is alias use in SQL as "...FROM table.column AS `alias`..."<br>
and also as first argument for \Nette\Localization\Itranslator::translate method<br>
$this->grid->table('table')<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->select('alias'=>'table.column@annotation')<br>
### Available annotations in both Masala Grid and EditForm<br>
@Api:Demo (not show column in all actions of ApiModule\DemoPresenter)<br>
@Api:Demo:default (not show column in default action of ApiModule\DemoPresenter)<br>
@addMultiSelect (create multiselect from table column)<br>

### Available annotations in Masala FilterForm only<br>
@addDate (add datetimepicker as filter)<br>
@addCheckbox (add checkbox as filter)<br>
@addSelect (add selectbox as filter)<br>
@addText (add text input as filter)<br>
@fetch (set first available default value in FilterForm)<br>
@unfilter (does not render filter for given column)<br>

### Available annotations in Masala Grid only<br>
@hidden (does not render nor select column from table)<br>
@text (render text input in grid row)<br>
@textarea (rendet textarea input in grid row)<br>
@unrender (select column for filtering and where clause but not render in grid)<br>

### Available annotations in both Masala EditForm only<br>
@disable (render but disable column)<br>
@multiupload (->addMultipleUpload)<br>
@onchange (->setAttribute("onchange", "submit()")<br>
@upload (->addUpload)<br>
@unedit (does not render column)<br>
