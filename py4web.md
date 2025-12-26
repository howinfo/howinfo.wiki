# PY4WEB web framework

Website: https://py4web.com

Repo: https://github.com/web2py/py4web

License: BSD

## If at America

For America users: replace eu.pythonanywhere.com with pythonanywhere.com

## Installing PY4WEB to eu.pythonanywhere.com

https://eu.pythonanywhere.com/user/name/webapps/

Configuration for name.eu.pythonanywhere.com

### Code

Change all `name` to your own username.

Source code: `/home/name`

Working directory: `/home/name`

WSGI configuration file: `/var/www/name_eu_pythonanywhere_com_wsgi.py` with this content:

```
import os
import sys

# 1. Paths
path = '/home/name'
if path not in sys.path:
    sys.path.insert(0, path)
os.chdir(path)

# 2. ENVIRONMENT, important for dashboard
os.environ["PY4WEB_DASHBOARD_MODE"] = "full"
os.environ["PY4WEB_APPS_FOLDER"] = "/home/name/apps"
os.environ["PY4WEB_PASSWORD_FILE"] = "/home/name/password.txt"

# 3. WSGI app
from py4web.core import wsgi
application = wsgi(apps_folder='/home/name/apps')
```

Python version: 3.11 (because it did not work with Python 3.13)

### Virtualenv

```
/home/name/.virtualenvs/py4web-311
```

### Security

Force HTTPS: Enabled

### Static Files

```
URL       Directory
/static/  /home/name/apps/_dashboard/static	 
/static/  /home/name/apps/_default/static	 
/static/  /home/name/apps/_documentation/static	 
/static/  /home/name/apps/_minimal/static	 
/static/  /home/name/apps/_scaffold/static	 
/static/  /home/name/apps/showcase/static	
```

### Bash Console commands

```
mkvirtualenv py4web-311 --python=python3.11
workon py4web-311
pip install py4web ombott yatl pydal
cd /home/name
py4web set_password
chmod 600 password.txt
chmod -R 755 /home/name/apps/_dashboard
```

Alternatively, at https://eu.pythonanywhere.com/user/wekan/webapps/
Virtualenv: `/home/name/.virtualenvs/py4web-311`
Click: `Start a console in this virtualenv`
and run pip and py4web commands there.

### URLs

After all changes, at https://eu.pythonanywhere.com/user/wekan/webapps/
`Reload name.eu.pythonanywhere.com` and clean browser cache,
all but not cookies.

https://name.eu.pythonanywhere.com

https://name.eu.pythonanywhere.com

https://name.eu.pythonanywhere.com/showcase

https://name.eu.pythonanywhere.com/_dashboard
