If you upgrade your Parties version, for example: 1.5 > 1.6, you can encounter some database problems.
<br>
## Database YAML
Right now, it's impossible to do a porting of an old version database into a new one. The only way to do it's to convert your database into MySQL and upgrade Parties.<br>
<br>
Why that? Because with Parties 1.6 the database changed structure and it's not safe convert an old party data.
<br>
<br>
## Database MySQL
You can do it following these upgrading rules:<br>
Parties <b>1.4.X</b> ----> <b>Parties 1.5.X</b><br>
Parties <b>1.5.X</b> ----> <b>Parties 1.6.X/1.7.X</b><br>
<br>
Database automatically create a new copy of the table then insert all information there.