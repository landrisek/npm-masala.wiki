In config.neon:<br>
**parameters:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;filterDate: Y-m-d<br>
&nbsp;&nbsp;&nbsp;&nbsp;filterTime: Y-m-d H:i:s<br>
&nbsp;&nbsp;&nbsp;&nbsp;builderDate: GET_FORMAT(DATE,"EUR")<br>
&nbsp;&nbsp;&nbsp;&nbsp;builderTime: GET_FORMAT(DATE,"EUR")<br>
&nbsp;&nbsp;&nbsp;&nbsp;gridDate: d.m.Y<br>
&nbsp;&nbsp;&nbsp;&nbsp;gridTime: d.m.Y H:i:s<br>
Filter date and time format is used for formating dates and times in data querries. Builder date and time will be returned in filter selectboxes. Grid date and time is used in filter text inputs.        
