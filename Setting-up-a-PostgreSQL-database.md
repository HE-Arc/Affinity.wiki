Ruby recommends having three database when developping, respectively for development, testing, and production.

To use postgresql database, replace the line `gem 'sqlite3'` with `gem 'postgresql'` in your _Gemfile_ file. You might also want to rerun a `bundle install` command to make sure the postgresql gem is installed.

You obviously need a PostgreSQL installation on your computer.

Then, you want to replace your _database.yml_ file in the config folder with the following code, making sure to replace <> accordingly to your setup.

```
development:
  adapter: postgresql
  encoding: utf8
  database: <project_name>_development
  pool: 5
  username: <username>
  password: <password>

test:
  adapter: postgresql
  encoding: utf8
  database: <project_name>_test
  pool: 5
  username: <username>
  password: <password>

production:
  adapter: postgresql
  encoding: utf8
  database: <project_name>_production
  pool: 5
  username: <username>
  password: <password>
```