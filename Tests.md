### MockFacade
If you want to test imported csv, you need to copy them to folder /test/components like this [example](https://github.com/landrisek/Masala/blob/master/tests/components/content-write-replace.csv) with webalize namespace and action of controller (presenter).<br>
For adding tests $_GET parameters used in mocked presenter url used key test parameters:<br>
**parameters:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;**masala:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;tests:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;parameters:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;name: testName<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;id: 4<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;date: '2017-4-12'<br>
If there is missing test parameter, test can fails trying to provide proper [presenter life cycle](https://doc.nette.org/en/2.4/presenters#toc-processing-presenter-action). Date has to be always set in quotes as under nette framework it can be  unintended convert to [DateTime object](https://api.nette.org/2.4/DateTime.html)<br>
For testing user setting and correct updates to DB add to your config:<br>
**parameters:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;**masala:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;tests:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;user:[primaryColumn:Value,password:password]<br>
For test parameters of specific presenter add to your config:<br>
**parameters:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;**masala:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;tests:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;presenters:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;App\MyNamespace\MyPresenter:[parameter:value,parameter2:value2]<br>