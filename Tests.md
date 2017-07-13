### MockService
As stated [config parameters section](https://github.com/landrisek/Masala/wiki/Configuration) Masala\EditForm will call through Masala\MockService all services methods defined in config. Masala\EditFormTest will test all this calls automatically.<br>
If you want to test imported csv, you need to copy them to folder /test/components like this [example](https://github.com/landrisek/Masala/blob/master/tests/components/customers-subscribers-import.csv) with webalize namespace and action of controller (presenter).<br>
In parameter config section then you define:<br>
**parameters:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;**mockService:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;import:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Namespace\MyPresenter:%appDir%/MyModule/templates/PresenterName/action.latte<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Namespace\OtherPresenter:otherAbsolutePath<br>
For adding tests $_GET parameters used in mocked presenter url used key testParameters:<br>
**parameters:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;**mockService:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;testsParameters:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;name: testName<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;id: 4<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;date: '2017-4-12'<br>
If there is missing test parameter, test can fails trying to provide proper [presenter life cycle](https://doc.nette.org/en/2.4/presenters#toc-processing-presenter-action). Date has to be always set in quotes as under nette framework it can be  unintended convert to [DateTime object](https://api.nette.org/2.4/DateTime.html)<br>
For testing user setting and correct updates to DB add to your config:<br>
**parameters:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;**mockService:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;testUser:[primaryColumn:Value]<br>
If your presenter are using special kind of injecting service, you can mock them for testing purposes:<br>
Add to your neon.config file, e.g.:<br>
&nbsp;&nbsp;&nbsp;&nbsp;**parameters:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**services:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;request: 'createServiceHttp__request'<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;user: 'createServiceSecurity__user'<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;dom: 'Sunra\PhpSimple\HtmlDomParser'<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**testUser:** [id: 1, password: myPass, username: myUser]
You can use direct call to DI Container or namespace path. Second option is recommended.