### Controller action method<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function actionDefault(): void {
        $this->template->props = $this['builder']->table($this->translationsModel->getSource())
                                      ->select('name_cs', 'název v češtině')
                                      ->where('status', 'translated')
                                      ->props();
    }
Result in SqlBuilder:<br>
Key of array is alias use in SQL as "...FROM table.column AS `alias`..."<br>
and also as first argument for \Nette\Localization\Itranslator::translate method<br>
$this->grid->table('table')<br>