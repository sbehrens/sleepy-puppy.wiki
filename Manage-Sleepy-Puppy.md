Sleepy Puppy uses `manage.py` to perform management tasks.  The manage.py file is located in the root of the application.  

The following commands and functions are available for you to use.

### runserver
runserver will start the Flask application with the default Flask web server.

`python manage.py runserver`

### create_db
create_db will create a database with the capture table.

`python manage.py create_db`

### drop_db
drop_db will drop the database.

`python manage.py drop_db`

### create_login
create_login will create an admin account you can use to log into the UI.

`python manage.py create_login user1`

### make_shell_context
make_shell_context creates a python REPL with several default imports in the context of the app.

`python manage.py make_shell_context`

### create_bootstrap_assessment
create_bootstrap_assessment will seed the application with a general assessment and a few default payloads.  Recommended.

`python manage.py create_bootstrap_assessment`

### list_routes
list_routes will display the routes for the command.

`python manage.py list_routes`
