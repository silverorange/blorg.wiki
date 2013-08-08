Blörg uses [MDB2](http://pear.php.net/package/MDB2 PEAR) as a database
abstraction layer. This should, in theory, enable Blörg to run on
multiple databases.

PostgreSQL
==========

Blörg is primarily developed on PostgreSQL so it is 100% compatible. The
version we are using is 8.2. PostgreSQL 8.1 or greater is required because
of the time zone functions.

MySQL
=====

Note: Make sure you increase the ```max_recursion_depth``` of MySQL. Some of
the stored procedures use recursion.

MDB2
----
 * Patches:
   * Columns with the type of ```TINYINT(1)``` are converted to PHP booleans
     when queried. See boolean-text-patch.diff
   * Columns with the type of ```TEXT``` are detected as ```BLOB``` in MDB2.
     See boolean-text-patch.diff

Creation Package
----------------
The creation package is responsible for sorting SQL source files according to
their dependencies. Originally written for PostgreSQL, It required a few
changes to work with MySQL:
 * The creation package was updated to support MySQL syntax, including
   ```CREATE PROCEDURE```.
 * The creation package was updated to support reading larger function
   definitions that aren't enclosed by ```$$```.

Table Definition Issues
-----------------------
 * In many tables there is a column named ```show```. Show is a reserved word
   in MySQL and when used as a column name will cause a syntax error. Example
   [SiteArticle](https://github.com/silverorange/site/blob/master/sql/pgsql/tables/Article.sql).
   This was fixed by renaming columns from ```show``` to ```visible```.
 * Tables that contain two or more columns that default to
   ```CURRENT_TIMESTAMP```. The MySQL parser complains with: _Incorrect table
   definition; there can be only one TIMESTAMP column with CURRENT_TIMESTAMP
   in DEFAULT or ON UPDATE clause._ This was fixed by creating a separate file
   ending in ```.mysql.sql``` for MySQL databases and a ```.pgsql.sql``` file
   for PostgreSQL databases.

Views
-----
 * Interval syntax is slightly different in MySQL. "interval '1 week'" becomes
   "interval 1 week" in MySQL. This was fixed by creating a separate file
   ending in ```.mysql.sql``` for MySQL databases and a ```.pgsql.sql``` file
   for PostgreSQL databases.

Other Issues
------------
Several stored procedures need a MySQL-specific version.

### Converted
 * ```convertTZ()``` 
 * ```convertToUTC()```
 * ```date_trunc()``` - equivalent MySQL function created
 * ```findArticle()```
 * ```getArticlePath()```
 * ```getAdminMenu()```
 * ```getArticleNavBar()``` & ```getArticlePathInfo()```
 * ```date_part()``` - used in Blorg and doesn't exist in MySQL. Replaced
   ```date_part()``` with generic SQL ```extract()```.

### Unconverted
 * updateAdminUserHistory() - MySQL 5.0 does not allow limits in subqueries,
   this could cause problems elsewhere.