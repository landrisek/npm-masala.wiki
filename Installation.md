1) Install [composer](https://getcomposer.org/download/) if you don't have it yet<br>
2) **Add to your composer.json repositories section**<br>
"repositories": {<br>
&nbsp;&nbsp;&nbsp;&nbsp;"landrisek/Masala": {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"type": "package",<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"package": {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"name": "landrisek/Masala",<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"version": "0.9",<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"source": {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"url": "https://github.com/landrisek/Masala/",<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"type": "git",<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"reference": "master"<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
}<br>
**And to require section:**<br>
"require": {<br>
&nbsp;&nbsp;&nbsp;&nbsp;"landrisek/Masala": "0.9",<br>
}<br>

Creating repositories section can be little annoying but it is neccessary to make clear that Masala is still evolving. In future it will be replaced by simple "landrisek/Masala" require statement. <br>

3) Run composer require landrisek/Masala:0.9<br>
4) Copy files from Masala/assets to your assets folder and add to masala configuration section name of folder under key **assets** (see [wiki configuration page](https://github.com/landrisek/Masala/wiki/Configuration))<br>
5) Register extension in configuration file (see [wiki configuration page](https://github.com/landrisek/Masala/wiki/Configuration))<br>
6) Run Masala/install/install.sql query. If modyfing name of tables, use configuration section (see [wiki configuration page](https://github.com/landrisek/Masala/wiki/Configuration)). Check your name of user table where foreign keys will be placed by installations queries and collation and charset, default is UTF8_czech_ci
### PHP Vendor dependencies: 
[Nette framework](https://nette.org/), [PHPExcel](https://github.com/PHPOffice/PHPExcel)<br>
### JS Node dependencies: 
[react](https://facebook.github.io/react/), [webpack](https://webpack.js.org/), [bootstrap framework](http://getbootstrap.com/), [jquery](https://jquery.com/)<br>
You can find more in [config folder](https://github.com/landrisek/Masala/tree/master/config)
