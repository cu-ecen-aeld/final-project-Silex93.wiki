# Introduction

Web applications are very popular due to their security, scalability, portability ,structured development and ever increasing amount of functionality. In most web application deployments, they follow the three-tier architecture which consists of the presentation tier, application tier and the data tier. More on web application architecture can be found [here](https://www.clickittech.com/devops/web-application-architecture/)
and [here](https://www.ibm.com/topics/three-tier-architecture)

In the grand scheme of things, these layers are implemented by different actors working with each other. These typically are:

* A Computer System
* An Operating System
* A Web Server
* An Application Server
* An Application
* A Database
* A Web Browser

This tutorial, we are going to setup a flask application within our own build of Yocto Linux. The intention is that once the image is booted up, the Flask application would be running an accessible at the address/port specified thanks to the other supporting elements.Of course the web browser is up to the client so we have no control of that.For this tutorial, we would be using the following software for each:

- Jetson Nano 2gb(Computer)
- Yocto Linux (Operating System)
- Nginx (Web Server)
- Gunicorn(Application Server)
- Flask (Application)
- PostgreSQL (Database)

# Pre-requisites

Make sure to setup your host machine with the right pre-requistes as described here:https://docs.yoctoproject.org/brief-yoctoprojectqs/index.html#build-host-packages

# Initial Setup

We would be using the repo here https://github.com/OE4T/tegra-demo-distro.git as it is a good starting point for working with the jetson nano 2gb since it comes with many layers which we would need already added for us as git submodules. 

Clone that repo, switch the branch and then setup the relevant submodules as shown below:

```Shell
 git clone https://github.com/OE4T/tegra-demo-distro.git
 cd tegra-demo-distro
 git checkout kirkstone-l4t-r32.7.x
 git submodule update --init
```
Now we need to setup the environment with our specific machine. Do this by running:

```Shell
source ./setup-env --machine jetson-nano-2gb-devkit

```

This would allow us to now run bitbake commands. Remember you need to rerun the source command whenever you logout and log back in!

# Adding our own layer

You would notice there a several layers already included within the repos directory. The layer directory contains symlinks to the individual layers added to the repos directory(which was pulled using the submodule init command).
The first thing we should do is create and add our own layer for this project. More on layers is available [here](https://docs.yoctoproject.org/dev/dev-manual/layers.html).

First in the tegra-demo-distro directory, you MUST the following command whenever using any bitbake/devtool/recipetool etc commands:

```Shell
source ./setup-env
```
OR  
```Shell
. ./setup-env
```


For this, cd into the layers/ directory and then run:
```Shell
bitbake-layers create-layer meta-aesd-webapp
bitbake-layers add-layer meta-aesd-webapp

```


This would create a layer with example configurations and then it would add it to our conf/local.conf file so it would be included when bitbake looks for recipes when we build our targets. This is done by simply editing the bblayers.conf file located in build/conf. Add to the BBLAYERS variable the path of your layer which you created.


# Adding and configuring nginx to our layer

As mentioned before we would like to use Nginx as our web server. There is a layer known as meta-webserver which contains recipes for different types of webservers. To add this layer to our project 

Create a symbolic link to the layer. Similar to meta-networking and meta-oe. This layer is already within our repo directory. So to create a symbolic link inside of the layers directory:

```Shell
cd layers/
ln -s ../repos/meta-openembedded/meta-webserver meta-aesd-webserver
```

Then to add this layer to our build, once again append it within the build/conf/bblayers.conf.

Next, we want to customize the nginx [recipe ](https://github.com/openembedded/meta-openembedded/blob/7e7f670f4b38d07985e24980044cd26cd346cc76/meta-webserver/recipes-httpd/nginx/) so it comes pre-configured with settings we want. Typically we don't directly modify recipes but rather we use bbappend files to alter recipes to our liking. For our purposes, we want to provide a different config file than the default one located [here](https://github.com/openembedded/meta-openembedded/blob/7e7f670f4b38d07985e24980044cd26cd346cc76/meta-webserver/recipes-httpd/nginx/files/nginx.conf)

To create a bbappends which targets the nginx recipe

```Shell
cd layers
recipetool newappend meta-aesd-webapp nginx
```

This would create the bbappends file and the right directory structure within our custom layer.

Now we simply have one file to add to our bbappends file. Add the following line

```Bitbake 
FILESEXTRAPATHS:prepend := "${THISDIR}/files:" 
```

This just prepends our files directory(in our  to all the paths being searched within the recipe.Now we add our custom nginx.conf which would get used instead of the default one.

```Shell
cd meta-aesd-webapp/recipes-httpd/nginx
mkdir files
touch nginx.conf
```

For the `nginx.conf` contents, you basically want to modify the structure to look as similar as possible to what is shown below. The base `nginx.conf` that I used is found in the recipe which we would be appending to. You can see the original one [here](https://github.com/openembedded/meta-openembedded/blob/7e7f670f4b38d07985e24980044cd26cd346cc76/meta-webserver/recipes-httpd/nginx/files/nginx.conf).
The modified one I used which works with nginx 1.252 is shown below :

```Nginx
user www;
worker_processes 1;
pid /run/nginx/nginx.pid;
include /etc/nginx/modules-enabled/*.conf;
error_log /var/log/nginx/error.log warn;

events
{
	worker_connections 768;
	# multi_accept on;
}

http
{
	# Basic Settings
	sendfile on;
	tcp_nopush on;
	tcp_nodelay on;
	keepalive_timeout 65;
	types_hash_max_size 2048;
	# server_tokens off;

	# server_names_hash_bucket_size 64;
	# server_name_in_redirect off;

	include /etc/nginx/mime.types;
	default_type application/octet-stream;

	# SSL Settings
	ssl_protocols TLSv1 TLSv1.1 TLSv1.2 TLSv1.3; # Dropping SSLv3, ref: POODLE
	ssl_prefer_server_ciphers on;

	## Logging
	access_log /var/log/nginx/access.log;
	error_log /var/log/nginx/error.log;

	## Gzip settings
	gzip on;

	gzip_vary on;
	gzip_proxied any;
	gzip_comp_level 6;
	gzip_buffers 16 8k;
	gzip_http_version 1.1;
	gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;


	server
	{
		listen 80;
		server_name localhost;

		location /
		{
			# checks for static file, if not found proxy to app
			try_files $uri @proxy_to_app;
		}


		location @proxy_to_app
		{
			proxy_pass http://127.0.0.1:8000; # Gunicorn address and port
			proxy_set_header Host $host;
			proxy_set_header X-Real-IP $remote_addr;
			proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
			proxy_set_header X-Forwarded-Proto $scheme;
		}

		# Additional configuration options, such as SSL, access logs, etc., can be added here
	}

	## Virtual Host Configs
	include /etc/nginx/conf.d/*.conf;
	#include /etc/nginx/sites-enabled/*;
}
```

The main changes are:

* Commenting out `#/etc/nginx/sites-enabled/*`. This includes a default server configuration which would interfere with our setup since we would like to use port 80.

* We add a server directive to listen on port 80. This is the standard port for http traffic and its what browsers use by default. We want to use http for our application so we add this block inside `http{}`

```Nginx
server
	{
		listen 80;
		server_name localhost;
}

```
* Next we add a location directive with a path of `"/"`. This means if anyone navigates to we IP address the server is hosted on or simply just requesting a file such as `<Address>/file.txt`, this config would handle it. More on this [here](http://nginx.org/en/docs/http/ngx_http_core_module.html#location)

```Nginx
location /
		{
			# checks for static file, if not found proxy to app
			try_files $uri @proxy_to_app;
		}
```
* Also above we added `try_files $uri @proxy_to_app`. This just means that when navigating to this location, it would check if a file at `$uri exists` and if not, the location labeled `"proxy_to_app"` would be used. This is useful to preserve the ability to server basic static files without forwarding the request. More on this directive [here](http://nginx.org/en/docs/http/ngx_http_core_module.html#try_files)

* Of course we have to define the proxy_to_app location which we do below:
```Nginx
location @proxy_to_app
		{
			proxy_pass http://127.0.0.1:8000; # Gunicorn address and port
			proxy_set_header Host $host;
			proxy_set_header X-Real-IP $remote_addr;
			proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
			proxy_set_header X-Forwarded-Proto $scheme;
		}
```
Since nginx acts as an intemediary between the client and the Gunicorn WSGI server, we would like to add information which may be otherwise lost as from the perspective of the Flask/Gunicorn server, the client would be nginx. So to do this we set additional headers. These headers are set using the `proxy_set_header` and these are all explained at [nginx.org/en/docs/http/ngx_http_core_module.html under "Embedded Variables"](https://nginx.org/en/docs/http/ngx_http_core_module.html#variables). Also the `proxy_pass` is used to specify the destination address which in our case is the gunicorn instance running on localhost at port 8000.

More information on configuring an nginx location as a reverse proxy is located [here](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)

To actually add nginx to our build, there a multiple ways of doing this but for simplicity, we would edit the `build/conf/local.conf` file directly. To the bottom of the conf file add:

```Bitbake
IMAGE_INSTALL:append = " nginx"
```
Note that you need a space before 'nginx'.

# Adding and configuring PostgreSQL to our layer

Now we want to add postgreSQL to our image. Fortunately the recipe for postgresql is already included within the meta-oe layer which is included in the project by default.
So now we just add it to our custom image or `local.conf` file with something like:


```Bitbake
IMAGE_INSTALL:append = " nginx postgresql"
```

By default, PostgreSQL recipe is set to not auto-start the postgres service. You can check this within the recipe right [here](https://github.com/openembedded/meta-openembedded/blob/402affcc073db39f782c1ebfd718edd5f11eed4c/meta-oe/recipes-dbs/postgresql/postgresql.inc#L44). So we would like to change that with an appends file similar to what we did for nginx. First lets create our bbappends file similar to last time.


```Shell
cd layers
recipetool newappend meta-aesd-webapp postgresql

```

Now within the appends file, we add the line:

```Bitbake
SYSTEMD_AUTO_ENABLE:${PN} = "enable" 
```

Now it should cause postgresql service to autostart.

Before using the database, we need to initialize the database cluster. to do this, there is a program known as `postgresql-setup`. The problem is we want this to run on the actual target machine (jetson nano). So to do this we use a special function called `pkg_postinst_ontarget`. More on post-installation scripts can be found [here](https://docs.yoctoproject.org/dev/singleindex.html#post-installation-scripts).

Edit the bbappends file so it now looks like this:

```Bitbake
SYSTEMD_AUTO_ENABLE:${PN} = "enable"
pkg_postinst_ontarget:${PN}(){
	${bindir}/${PN}-setup initdb
}
```

Now our image would contain postgresql which systemd would start up upon boot and would be initialized.

# Adding gunicorn flask and sqlalchemy python packages

For our flask application deployment, we would need several python packages. 

For flask we would need to add the Flask extension.
Recall our Applications server is going to be gunicorn so we would need to add that to our image as well.
To interact with out database, although not necessary,it is very common to use an [ORM](https://www.freecodecamp.org/news/what-is-an-orm-the-meaning-of-object-relational-mapping-database-tools/). A very popular one in the python world is SQLAlchemy so we will be adding that too.

Fortunately all of these recipes are already included in the meta-python layer which is included in our project already. So now we just have to add these to our image or `local.conf`. The line we added should now look like this:

```Bitbake
IMAGE_INSTALL:append = " nginx postgresql python3-gunicorn python3-flask python3-sqlalchemy"
```


# Adding a custom recipe for the python psycopg2 package

Although something we won't explicitly use it, [psycopg2 ](https://www.psycopg.org/) is a python package that sqlAlchemy uses inorder to connect to a postgreSQL database. 

We would like this python package but unfortunately I have run into problems with the two recipes available that I have found previously so we are going to just create our own recipe.To do this, we are going to use a useful tool called [pipoe](https://pypi.org/project/pipoe/). This creates recipes for us based on a pip package that exists.

See the documentation at [this link](https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/Yocto-Python-Recipe-Guide-for-Non-Python-People#using-pipoe) regarding use of pipoe

Create the location where the recipe would live by doing:

```Shell
mkdir -p meta-aesd-webapp/recipes-devtools/psycopg2
```
Next cd to the newly created directory and run

```Shell
pipoe -p psycopg2
```

You may get a warning about licensing, just type "LGPLv3" (based on the licensing used [here](https://www.psycopg.org/license/))

This should generate a `psycopg2_x.x.x.bb` file. To avoid warnings and issues, edit to `inherit setuptool3` instead of `setuptools` and also add `pypi`. The `inherit` line should now look like:

```Bitbake
 inherit setuptools3 pypi 
```

Also, to build this package, we require dependencies on the postgresql package uses so lets add:

```Bitbake
DEPENDS = "postgresql"
```

right after the line with "LIC_FILES_CHKSUM".

Now if we went and try to build demo-image-full or python-psycopg2, we would run into this error:

```Shell
NOTE: Executing Tasks
ERROR: python-psycopg2-2.9.9-r0 do_compile: 'python3 setup.py bdist_wheel ' execution failed.
ERROR: python-psycopg2-2.9.9-r0 do_compile: ExecutionError('/home/kroosier/AESD/tegra-demo-distro/build/tmp/work/armv8a-oe4t-linux/python-psycopg2/2.9.9-r0/temp/run.do_compile.709900', 1, None, None)
ERROR: Logfile of failure stored in: /home/kroosier/AESD/tegra-demo-distro/build/tmp/work/armv8a-oe4t-linux/python-psycopg2/2.9.9-r0/temp/log.do_compile.709900
Log data follows:
| DEBUG: Executing shell function do_compile
| running bdist_wheel
| running build
| running build_py
| creating build
| creating build/lib.linux-x86_64-3.10
| creating build/lib.linux-x86_64-3.10/psycopg2
| copying lib/tz.py -> build/lib.linux-x86_64-3.10/psycopg2
| copying lib/_ipaddress.py -> build/lib.linux-x86_64-3.10/psycopg2
| copying lib/sql.py -> build/lib.linux-x86_64-3.10/psycopg2
| copying lib/pool.py -> build/lib.linux-x86_64-3.10/psycopg2
| copying lib/errors.py -> build/lib.linux-x86_64-3.10/psycopg2
| copying lib/__init__.py -> build/lib.linux-x86_64-3.10/psycopg2
| copying lib/extras.py -> build/lib.linux-x86_64-3.10/psycopg2
| copying lib/_range.py -> build/lib.linux-x86_64-3.10/psycopg2
| copying lib/_json.py -> build/lib.linux-x86_64-3.10/psycopg2
| copying lib/errorcodes.py -> build/lib.linux-x86_64-3.10/psycopg2
| copying lib/extensions.py -> build/lib.linux-x86_64-3.10/psycopg2
| running build_ext
|
| Error: pg_config executable not found.
|
| pg_config is required to build psycopg2 from source.  Please add the directory
| containing pg_config to the $PATH or specify the full executable path with the
| option:
|
|     python setup.py build_ext --pg-config /path/to/pg_config build ...
|
| or with the pg_config option in 'setup.cfg'.
|
| If you prefer to avoid building psycopg2 from source, please install the PyPI
| 'psycopg2-binary' package instead.
|
| For further information please check the 'doc/src/install.rst' file (also at
| <https://www.psycopg.org/docs/install.html>).
|
| ERROR: 'python3 setup.py bdist_wheel ' execution failed.
| WARNING: exit code 1 from a shell command.
ERROR: Task (/home/kroosier/AESD/tegra-demo-distro/layers/meta-aesd-webapp/recipes-psycopg/psycopg/python-psycopg2_2.9.9.bb:do_compile) failed with exit code '1'
NOTE: Tasks Summary: Attempted 1575 tasks of which 1567 didn't need to be rerun and 1 failed.

```

A fix was implemented for this via a patch as shown [here](https://docs.yoctoproject.org/pipermail/meta-virtualization/2015-August/001209.html). We can't use this exact [patch](https://git.yoctoproject.org/meta-cloud-services/tree/meta-openstack/recipes-devtools/python/python-psycopg2/remove-pg-config.patch?h=kirkstone) since it is related to a previous version of the psycopg2 source code rand it would fail to apply. So let's create the patch ourselves!

We are going to use the guidance from [here](https://wiki.yoctoproject.org/wiki/TipsAndTricks/Patching_the_source_for_a_recipe) to do this using devtool.

Since we are building psycopg2, we need the to install `libpq-dev` in debian/ubunutu based systems or `libpq-devel` on Centos/Fedora/Cygwin/Babun based systems.

Now run

```Shell
devtool modify python-psycopg2
```

You would have gotten output which looked something like:

``` 
Recipe python-psycopg2 now set up to build from /home/aesdstudent/tegra-demo-distro/build/workspace/sources/python-psycopg2
```

This would now extract the source tree to a directory within our build directory. We can now go in and modify what we need to change and then we can save the changes by committing them and then running `devtool update-recipe python-psycopg2`. This command would update our recipe with a patch!. 


Now cd to the directory that was created for us above.

According to the patch, the change we want to make is to the `setup.cfg` file by setting the [pg_config ](https://git.yoctoproject.org/meta-cloud-services/tree/meta-openstack/recipes-devtools/python/python-psycopg2/remove-pg-config.patch?h=kirkstone#n21) variable to `/bin/true`

Now on your system we need the location of pg_config. Get this by running 

```Shell
which pg_config 
```

This returns a path of `/usr/bin/pgconfig` for me so I'll be using that 

Using a text editor, open the `setup.cfg` file and change the `pg_config` line to the path obtained. So for me I set it to.

```Text
pg_config=/usr/bin/pg_config 
```


Now before committing, we can test the build by doing 

```Bitbake 
bitbake python-psycopg2 
```

This is possible because devtool actually changes the location `python-psycopg2` builds from to the new temporary directory instead of the SRC specified in our recipe. Now we are happy that it builds, we commit the changes using:

```Shell
git add setup.cfg setup.py
git commit -m "Modified for bitbake"

```

Now that we have commited, we can update our original recipe with the patch and the patch file by doing

```Shell
devtool update-recipe python-psycopg2 
```

If you check the directory containing the recipe we made, you will see the patch file created in a files/ directory as well as a modification to the actual recipe to include this patch!

Now that we are finished with the patch, we can use 

```Shell
devtool reset python-psycopg2 
```

Lastly, to include this in our image, we would again update our image or `local.conf` file so it now has:

```Shell
IMAGE_INSTALL:append = " nginx postgresql python3-gunicorn python3-flask python3-sqlalchemy python-psycopg2"
```

# Adding the Flask application to our image

Lastly, we have to add our actual flask application and make sure it runs at startup. To do this we are going to create a new recipe for the Flask application.

First run

```Shell
mkdir -p meta-aesd-webapp/recipes-aesd/aesdwebapp
cd meta-aesd-webapp/recipes-aesd/aesdwebapp
```
Now create a new file called `aesdwebapp_0.1.bb` inside this directory by using :

```Shell
touch aesdwebapp_0.1.bb
```

For the source code of the app, we are going to be using https://github.com/Silex93/aesdFlaskApp which is a basic example flask application.

Copy and paste the content below inside of `aesdwebapp_0.1.bb`

```Bitbake
LICENSE = "CLOSED"
SRC_URI = "git://github.com/Silex93/aesdFlaskApp.git;protocol=https;branch=master"
SRCREV = "463a254e29da304b940ccc79978a91b96dd414f4"
S = "${WORKDIR}/git"


inherit systemd

SYSTEMD_AUTO_ENABLE = "enable"
SYSTEMD_PACKAGES = "aesdwebapp"
SYSTEMD_SERVICE:${PN} = "aesdFlaskApp.service"


SRC_URI:append = " file://aesdFlaskApp.service "

FILES:${PN} += "${bindir}/aesdFlaskApp ${bindir}/aesdFlaskApp/*  ${systemd_unitdir}/system/aesdFlaskApp.service"

do_install () {
	#Install the flask application directories and files in /usr/bindir
	install -d ${D}${bindir}
	install -d ${D}${bindir}/aesdFlaskApp
	install -d ${D}${bindir}/aesdFlaskApp/templates
	
	install -m 0755 ${S}/app.py ${D}${bindir}/aesdFlaskApp/
	install -m 0755 ${S}/templates/index.html ${D}${bindir}/aesdFlaskApp/templates/
	
	#Install the startup script
	install -d ${D}/${systemd_unitdir}/system
	install -m 0644 ${WORKDIR}/aesdFlaskApp.service ${D}/${systemd_unitdir}/system
	
}
```
In the same location as the recipe, create a files directory and create a file called `aesdFlaskApp.service`. Inside this file, copy and paste the following

```desktop
[Unit]
Description=An Example Flask Application

[Service]
ExecStart=gunicorn -b 0.0.0.0:8000 app:app
WorkingDirectory=/usr/bin/aesdFlaskApp
User=postgres
Group=postgres


[Install]
WantedBy=multi-user.target
```

This recipe installs our application and starts it using the systemd service. For that, we specified a service file called aesdFlaskApp.service and that actually starts the flask app using gunicorn and running as the postgres user (important for ident authentication to postgres).

Once again, we must add this recipe to our list within out local,conf. It should now look like:

```Bitbake
IMAGE_INSTALL:append = " postgresql nginx python3-gunicorn python3-flask python3-sqlalchemy python-psycopg2 aesdwebapp"
```

# Build the image

Finally we can build the image, we do this simply by running 

```Shell

bitbake demo-image-full

```
This could take a couple hours depending on how good your host machine is, but successive builds would be much quicker!


# Flashing the image

Once the build is complete you could follow the instructions [here ](https://github.com/OE4T/meta-tegra/wiki/Flashing-the-Jetson-Dev-Kit) to flash the image. My rootfs.ext4 came up to be 14gb so have a sufficiently large sd card!

# Testing out the image

To check if postgre,nginx and aesdWebapp service is running we can do several tests:

```Shell
systemctl status postgresql
```

![image](https://github.com/cu-ecen-aeld/final-project-Silex93/assets/13033849/78afb828-dfe7-4e74-b209-e9badc9f0977)

```Shell
systemctl status nginx
```
![image](https://github.com/cu-ecen-aeld/final-project-Silex93/assets/13033849/c2388c9f-302e-4164-bb98-4cdfded4e124)

```Shell
systemctl status aesdFlaskApp
```
![image](https://github.com/cu-ecen-aeld/final-project-Silex93/assets/13033849/b83483f1-40bb-4435-8de7-285eade70116)

Note we see gunicorn is serving our flask app at port 8000. Now for the final test, we navigate to the device's ip address in our browser, by default the http port 80 is used which should redirect to our app served by gunicorn on port 8000. When i navigate to the address i get the page we are looking for:

![image](https://github.com/cu-ecen-aeld/final-project-Silex93/assets/13033849/2a261107-49d8-41fd-800f-5d357e32a6cf)


And thats it!!

You could of course add much more functionality to the flask web app or you could use a different web server like apache or even a different python web framework like django, or even a different language altogether in the form of ruby and ruby on rails!


NOTE while postgres does indeed run, I am not sure why the app fails to authenticate with it. The error recieved is:

```Shell
Traceback (most recent call last):
  File "/usr/lib/python3.10/site-packages/flask/app.py", line 2077, in wsgi_app
    response = self.full_dispatch_request()
  File "/usr/lib/python3.10/site-packages/flask/app.py", line 1525, in full_dispatch_request
    rv = self.handle_user_exception(e)
  File "/usr/lib/python3.10/site-packages/flask/app.py", line 1523, in full_dispatch_request
    rv = self.dispatch_request()
  File "/usr/lib/python3.10/site-packages/flask/app.py", line 1509, in dispatch_request
    return self.ensure_sync(self.view_functions[rule.endpoint])(**req.view_args)
  File "/usr/bin/aesdFlaskApp/app.py", line 23, in test_db
    connection = psycopg2.connect(
  File "/usr/lib/python3.10/site-packages/psycopg2/__init__.py", line 122, in connect
    conn = _connect(dsn, connection_factory=connection_factory, **kwasync)
psycopg2.OperationalError: connection to server at "localhost" (::1), port 5432 failed: FATAL:  Ident authentication failed for user "postgres"

```


This could be future work to figure out how to solve this. Editing the pg_hba.conf to trust any TCP connection works, but of course is very dangerous.


Note that this tutorial has a couple of vulnerabilities and should not be placed in a production environment without careful consideration the nginx/postgresql and flask web app configuration.
