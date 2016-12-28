# Provenance Graph Webviewer

This is a Python Flask application that renders provenance graphs for Datalog queries using GProM. The code is under `clients/pythonweb`. Before using the application you need to build and install gprom and edit the settings in `clients/ptyhonweb/provgraph_web/connsettings.py` to point the application to an Oracle database instance to be used to run queries.

## Demo Online Version

* [demo running on AWSD](http://ec2-35-164-188-60.us-west-2.compute.amazonaws.com:5000)

## Prerequisites

You need to install the required python packages, e.g., create a python virtual environment and run:

```shell
cd clients/pythonweb/provgraph_web
pip install -r requirements.txt
```

## Setup

Modify the connection settings in `connsettings.py` in `clients/ptyhonweb/provgraph_web/`:

```python
# Please change host, user, and password
GPROM_HOST=None
GPROM_DB='orcl'
GPROM_USER=None
GPROM_PASSWD=None
GPROM_PORT=1521
GPROM_BACKEND='oracle'
```

Note that `GPROM_DB` is the `SID` of an Oracle instance. You can also change to a different backend such as SQLite, but GProM support for other backends is less complete. For SQLite, just set `GPROM_DB` to the path of the `.db` file you want to use:

```python
# Please change host, user, and password
GPROM_HOST=''
GPROM_DB='/home/myuser/example.db'
GPROM_USER=''
GPROM_PASSWD=''
GPROM_PORT=1521
GPROM_BACKEND='sqlite'
```

Note that the other options are ignored but have to be set to a valid string.

## Starting the webserver

use `manage.py` in `clients/pythonweb`:

```shell
./manage.py runserver
```

you can then access the app by pointing your browser to `127.0.0.1:5000`.

## Building the Docker container

If you want to build a docker container, then copy your `connsettings.py` into `Docker/ProvenanceGraph-Web/` and build the image:

```
cd Docker/ProvenanceGraph-Web
docker build -t myprovweb .
```

Then to run the app:

```
docker run -d -p 5000:5000 myprovweb
```

The app is then available at `127.0.0.1:5000`. Note that the image does currently not support SQLite as a backend (the installed SQLite version is incompatible with GProM as of now).
