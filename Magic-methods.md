As Masala\ReactForm need to concat keys with numerics values with underscore (e.g. "_6"), Masala\IRowBuilder must treat this in update methods. This is provide in automatic test RowBuilder.phpt and depend on setting primary keys for testUser in config:<br>
**parameters:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;**mockService**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;testUser: ['primaryColumn':26]<br>
This test keep this magic under control.