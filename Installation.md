1) Install [composer](https://getcomposer.org/download/) if you don't have it yet<br>
2) **Add to your composer.json repositories section to require section:**<br>
"require": {<br>
&nbsp;&nbsp;&nbsp;&nbsp;"landrisek/Masala": "1.1",<br>
}<br>
or run composer require landrisek/Masala:1.1<br>
4) Copy files from Masala/assets to your public assets folder and add to masala configuration section name of folder under key **assets** (see [wiki configuration page](https://github.com/landrisek/Masala/wiki/Configuration))<br>
5) Register extension in configuration file (see [wiki configuration page](https://github.com/landrisek/Masala/wiki/Configuration))<br>
6) Run Masala/install/install.sql query. If modyfing name of tables, use configuration section (see [wiki configuration page](https://github.com/landrisek/Masala/wiki/Configuration)). Check your name of user table where foreign keys will be placed by installations queries and collation and charset, default is UTF8_czech_ci
### PHP dependencies: 
[Nette framework](https://nette.org/), [PHPExcel](https://github.com/PHPOffice/PHPExcel)<br>
### Javascript dependencies: 
[react](https://facebook.github.io/react/), [webpack](https://webpack.js.org/), [bootstrap framework](http://getbootstrap.com/), [jquery](https://jquery.com/)<br>
You can find more in [config folder](https://github.com/landrisek/Masala/tree/master/config)
### SQL dependencies:
Run [install.sql file on your database](https://github.com/landrisek/Masala/tree/master/config/install.sql)