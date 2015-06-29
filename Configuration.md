The following configuration options are set in the root of Sleepy Puppy.

`config-default.py` is the default configuration used by Sleepy Puppy.

```python
## Default Configuration File
import os

_basedir = os.path.abspath(os.path.dirname(__file__))

DEBUG = False

SECRET_KEY = os.getenv('secret_key', 'ThiSISMYDEEPDARKSECRET!@#')

CSRF_ENABLED = True
CSRF_SESSION_KEY = os.getenv('csrf_session_key', 'ThiSISMYDARKDARKDARKSECRET!@#')

SQLALCHEMY_DATABASE_URI = os.getenv('sleepypuppy_db', 'sqlite:////tmp/sleepy-db.db')

UPLOAD_FOLDER = os.path.join(os.path.dirname(os.path.abspath(__file__)), 'uploads')
UPLOAD_SCREENSHOTS_TO_S3 = False
S3_BUCKET = ""
S3_FILES_PREFIX = "sleepypuppy"

LOG_LEVEL = "DEBUG"
LOG_FILE = "sleepypuppy.log"

HOSTNAME = 'localhost' # for getting the JS file.
CALLBACK_HOSTNAME = HOSTNAME
CALLBACK_PROTOCOL = 'https' # http for local dev, https for deploy

# Email server configuration
# SES Options:
EMAILS_USE_SES = False
SES_REGION = 'us-east-1'

# SMTP Options:
MAIL_SERVER = 'localhost'
MAIL_PORT = 25
MAIL_SENDER =  os.getenv('sender', 'sleepypuppy@domain.com')
```

## Database Setup
Sleepy Puppy uses SQLAlchmey for object relational mapping.  The Database URI can be set as an environmental variable.  The Database URI is set in the following directive in `config-default.py`:

```python
# Database setup
SQLALCHEMY_DATABASE_URI = os.getenv('sleepypuppy_db', 'sqlite:////tmp/sketchy-db.db')
```

```python
# Database setup
SQLALCHEMY_DATABASE_URI = os.getenv('sketchy_db', 'sqlite:////tmp/sketchy-db.db')
```

The `config-default.py` file is currently set to use SQLite as the DBMS.  I suggest you use a more robust database management system, such as MySQL.  

An example MySQL string for Amazon RDS may look like the following:

```python
# Database setup
SQLALCHEMY_DATABASE_URI = 'mysql://sleepydb:super_password@sleepy.blahblah.us-west-1.rds.amazonaws.com:3306/sleepy'
```

If you change your database URI, you will need to recreate the DB tables by running:

```bash
python manage.py create_db
```



