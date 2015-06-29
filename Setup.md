Sleepy Puppy uses:
[Flask](http://flask.pocoo.org/) + [Gunicorn](http://gunicorn.org/) + [Nginx](http://wiki.nginx.org/Main)

##Prerequisites##
* Python2.7
* pip
* git

##Test Install##
This test install section will get you setup quickly in a non-production environment.  

###Grab the repo

    git clone https://github.com/sbehrens/sleepy-puppy.git
###Setup a Virtual Environment###

    sudo pip install virtualenv
    cd sleepy-puppy/
    virtualenv sleepyenv
    source sleepyenv/bin/activate
###Install the required dependencies

    python setup.py install
###Create the database

    python manage.py create_db
###Create a user to access the application

    python manage.py create_login username

###Test Startup###
If you are just testing out Sleepy Puppy, use the following to startup the environment via command line.

###Source Virtual Environment###

```
cd sleepy-puppy/
source sleepy/bin/activate
```

###Run the Flask Application###

    python manage.py runserver --host 0.0.0.0 --port 8000

Now that Sleepy Puppy is running, visit the host at: http://127.0.0.1:8000 and log in using the credentials  you created earlier.  Take a look at <SECTION> for instructions on how to try it out!

#Production Setup#
The following optional steps can be performed to configure Sleepy Puppy for a more production deployment.

The production setup includes Nginx, Gunicorn, and SSL configuration.  Gunicorn should have been installed when you ran the `setup.py` file.  The following steps assume you are running an Ubuntu system.  You will want to use a certificate that has been signed by a trusted certificate authority.  

## SSL Certificates

For this guide, we will use a self-signed SSL certificate. 

There are some great instructions for generating a certificate on the Ubuntu website:

[Ubuntu - Create a Self Signed SSL Certificate](https://help.ubuntu.com/12.04/serverguide/certificates-and-security.html)

The last commands you need to run from that tutorial are in the “Installing the Certificate” section:

```bash
sudo cp server.crt /etc/ssl/certs
sudo cp server.key /etc/ssl/private
```

Once you have finished the instructions at the link above, and these two files are in your /etc/ssl/certs and /etc/ssl/private, you are ready to move on in this guide.

## Nginx
Sketchy uses Gunicorn to serve up content on its internal 127.0.0.1 address. Nginx listens on 0.0.0.0 and proxies connections to Gunicorn for processing.

### Install Nginx

on ubuntu:
`sudo apt-get install nginx`

on osx:
`brew install nginx`
