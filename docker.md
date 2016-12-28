# Docker Support

We have automated builds setup for several [docker](https://www.docker.com/) images that enable users to quickly setup a working GProM system. These images are available on [https://hub.docker.com/](https://hub.docker.com/). 

## Overview of images

- `docker pull iitdbgroup/gprom-ubuntu-example-sqlite`: Ubuntu image with preinstalled GProM compiled to support the sqlite backend. Per default runs gprom CLI and connects to an sqlite database `gprom/src/examples/test.db` that is part of the GProM github repository
- `docker pull iitdbgroup/gprom-ubuntu-example-sqlite-datalog`: Same as `iitdbgroup/gprom-ubuntu-example-sqlite` but starts `gprom` with the Datalog frontend
- `docker pull iitdbgroup/gprom-debian-all-backends`: A debian image with GProM compiled with support for all backends and Java support

### General information

All images have gprom installed under `/usr/local/bin/gprom`. The source code git repository is available under `/gprom/src`. Most images are setup to start the gprom CLI when a container is created based on the image. To override this change the `--entrypoint` to the command you would like to run, e.g., 

~~~
docker run -ti --entrypoint /bin/bash iitdbgroup/gprom-ubuntu-example-sqlite
~~~

would create an interactive shell.

## Image iitdbgroup/gprom-ubuntu-example-sqlite

[![](https://images.microbadger.com/badges/image/iitdbgroup/gprom-ubuntu-example-sqlite.svg)](https://microbadger.com/images/iitdbgroup/gprom-ubuntu-example-sqlite "Get your own image badge on microbadger.com")

This image starts `gprom` with the Oracle SQL frontend connecting to the example SQLite database (stored in  `gprom/src/examples/test.db` in the image). For instance to start a new container run:

~~~
docker run -ti --name mygprom iitdbgroup/gprom-ubuntu-example-sqlite
~~~

This will start the container named `mygprom` and opens an interactive shell that runs `gprom`. An example session is shown below:

~~~
$docker run -ti --name mygprom iitdbgroup/gprom-ubuntu-example-sqlite 

GProM Commandline Client
Please input a SQL command, '\q' to exit the program, or '\h' for help
======================================================================

Oracle SQL - SQLite:/gprom/src/examples/test.db$SELECT * FROM r;
A|B|
----------------------------------------
1|1|
2|3|
Oracle SQL - SQLite:/gprom/src/examples/test.db$PROVENANCE OF (SELECT A FROM r);
A|PROV_R_A|PROV_R_B|
----------------------------------------
1|1|1|
2|2|3|
Oracle SQL - SQLite:/gprom/src/examples/test.db$\q
~~~

Note that `\q` quits the gprom CLI. This will stop the created container. To restart the `gprom` shell run

~~~
docker start -i mygprom
~~~

To start an bash shell in a GProM container overwrite the entrypoint:

~~~
docker run -ti --name gpromshell --entrypoint /bin/bash iitdbgroup/gprom-ubuntu-example-sqlite 
~~~

## Image iitdbgroup/gprom-ubuntu-example-sqlite-datalog


[![](https://images.microbadger.com/badges/image/iitdbgroup/gprom-ubuntu-example-sqlite-datalog.svg)](https://microbadger.com/images/iitdbgroup/gprom-ubuntu-example-sqlite-datalog "Get your own image badge on microbadger.com")

This is an extension of `iitdbgroup/gprom-ubuntu-example-sqlite` overriding the default commandline arguments to run `gprom` with the Datalog frontend. Example usage:

~~~
$docker run -ti iitdbgroup/gprom-ubuntu-example-sqlite-datalog
ERROR (logger.c:106) log level set to: 1
GProM Commandline Client
Please input a SQL command, '\q' to exit the program, or '\h' for help
======================================================================

Datalog - SQLite:/gprom/src/examples/test.db$Q(X) :- R(X,Y).
A0|
----------------------------------------
1|
2|
Datalog - SQLite:/gprom/src/examples/test.db$\q
$
~~~

## Image iitdbgroup/gprom-debian-all-backends

[![](https://images.microbadger.com/badges/image/iitdbgroup/gprom-debian-all-backends.svg)](https://microbadger.com/images/iitdbgroup/gprom-debian-all-backends "Get your own image badge on microbadger.com")

This image contains gprom build with support for all backend databases
