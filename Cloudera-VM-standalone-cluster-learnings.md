1> to access hive using beeline command :

<pre>
beeline -u jdbc:hive2://localhost:10000
</pre>

<pre>
show databases ; 
use `mydb`;
show tables ; 
</pre>




<pre>
beeline -u jdbc:hive2://localhost:10000 -f createtableMyTable.hql --verbose true
</pre>