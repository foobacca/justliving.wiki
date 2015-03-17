Installation instructions for the Just Living codebase.

If using a new ubuntu install, see [[Ubuntu Installation]]

## Requirements

* MySQL (Developed on version 3.23.58)
* PHP (Developed on version 4.3.7)

## Method

* [Clone the code](https://github.com/foobacca/justliving) (see [these instructions](https://help.github.com/articles/fork-a-repo/)  for using git)
* copy `config.php.sample` to `config.php` and edit as appropriate
* move `funcs.php` to somewhere on the server outside of the public html path, and change the path in the `config.php` file to point to it.
* set up the database tables
* start adding content :)

## Optional Software

* PhpMyAdmin
* PmWiki
* AwStats