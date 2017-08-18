**IBuilder::fetch**<br>
You can modify final data including styles with callback. In callback is passed IBuilder and row data in array format. No other data is allowed. It is considered for best practice to type callback parameters for future DI implementation in Masala<br>
**IRow**<br>
Masala\IRow overload all fetched columns as public properties, so it can be uses as ActiveRow. E.g., call $this->row->id would return id value of given row. To detect conflict of this public overloaded properties and private overload properties, there is InvalidStateException called also by automatic tests if conflict occured. All private properties of IRowBuilder begin on "row" (rowData, etc.) to avoid conflict. As long as you keep code standard to not using big letters in your name columns, you should be fine. However it means you should not have columns in your tables with same name as any private IRow stated   [here](https://github.com/landrisek/Masala/blob/master/services/Row.php). It is price for starightforward calling of columns from IRow<br> 
**Mock filter by NULL in select statement**<br>
In case you need independent filter process in Masala\IFetch:<br>
$this->grid->table('table')->select('alias'=>null)<br>
