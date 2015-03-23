# Installation

To run this app, you will need to have Python 2.7.x. It hasn't been tested with Python 3, but it may work. It has been tested against Python 2.7.6.

If you don't already, have it installed, [install PIP](http://pip.readthedocs.org/en/latest/installing.html). Then, navigate to the directory you wish to install the app to, and execute the following:

Clone the repo, and then cd into the repo's local directory:
```bash
git clone https://github.com/MarconiMediaGroup/M3U8-Creator.git
cd M3U8-Creator
```

Next, install virtualenv (if you don't already have it), create the virtualenv named "env," activate the environment and then cd into the source directory.
```bash
pip install virtualenv
virtualenv env
source env/bin/activate
cd src
```

Upgrade PIP, and then install the Python library requirements.
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

Now, set up the database. You'll be prompted to create a superuser. Set the username and password as you would like.
```bash
./manage.py syncdb
```

Collect all of the static files. This organizes everything into the /files/static folder for easy Web serving.
```bash
./manage.py collectstatic
```

Load in some default data fixtures. This sets up some default languages, countries, and channel categories.
```bash
./manage.py loaddata data.json
```

Finally, you're ready to run the local server.
```bash
./manage.py runserver
```

You can now use a Web browser to visit http://localhost:8000/admin, and sign in.
