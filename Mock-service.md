If your presenter are using special kind of injecting service, you can mock them for testing purposes:<br>
Add to your neon.config file, e.g.:<br>
&nbsp;&nbsp;&nbsp;&nbsp;**parameters:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**services:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;request: 'createServiceHttp__request'<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;user: 'createServiceSecurity__user'<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;dom: 'Sunra\PhpSimple\HtmlDomParser'<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**testUser:** [id: 1, password: myPass, username: myUser]
You can use direct call to DI Container or namespace path. Second option is recommended.