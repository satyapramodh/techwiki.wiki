Rails bundle issues:
For mysql2 gem error
sudo apt-get install libmysql-ruby libmysqlclient-dev
sudo apt-get install libmysqlclient-dev

For Curb error
sudo apt-get install libcurl4-openssl-dev

PG issues encoding issues
https://stackoverflow.com/questions/16736891/pgerror-error-new-encoding-utf8-is-incompatible#_=_

For PG restore
pg_restore -U db_user -n public -c -1 -d db_name 123.dump

devise
Devise.token_generator.digest(User, :confirmation_token, encrypted_token) = decrypted token


<b>Nice articles</b> <br>
Design Patterns in Ruby: Observer, Singleton <br>
http://www.sitepoint.com/design-patterns-in-ruby-observer-singleton/
<br>
Does ruby have real multi threading <br>
http://stackoverflow.com/a/57802/1124639
<br>
GIL - Global Interpreter Lock <br>
http://www.jstorimer.com/blogs/workingwithcode/8085491-nobody-understands-the-gil <br>
http://www.jstorimer.com/blogs/workingwithcode/8100871-nobody-understands-the-gil-part-2-implementation

<br><br>
<b>Sitemap</b>
http://status203.me/2015/04/11/rails-sitemap-heroku-aws/ <br>
https://github.com/kjvarga/sitemap_generator <br>