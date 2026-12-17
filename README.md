# pg-backup-api

A server that provides an REST API to interact with Postgres backups.

## Installation

This tool is supposed to be installed in the same server where Barman is already
set up and running.

### Package installation

Configure EDB repos 2.0 and install the package `pg-backup-api` using your
package manager.

### Installation from source code

1. Clone this repository, e.g.:

```bash
git clone https://github.com/EnterpriseDB/pg-backup-api.git
```

2. Install `pg-backup-api` and its requirements:

```bash
cd pg-backup-api/pg_backup_api
sudo python3 setup.py install
```

**Note:** `pg_config` application should be in your `PATH` because `psycopg2` is
in the dependency tree. Besides that, you also need the `libpq` C library in
your system (`libpq-dev` package on Debian based, or `libpq-devel` package on
RedHat based).

## Running the Flask app

### Manually

As Barman user run:

```bash
pg-backup-api serve
```

The above comand will start up the REST API as a development server. If you
want to run the REST API as an WSGI application, use the approach described in
the `Service` section.

**Note:** by default `pg-backup-api` runs on port `7480`. You can override that
behavior by passing `--port N` to `serve` command, being `N` the port to listen
on.

### Service

When running `pg-backup-api` as a service we set up the application to run
through `gunicorn`. Please install `gunicorn` before proceeding if it is missing
in your environment.

If you intend to run `pg-backup-api` from a local source directory, then you
need to set up the `pg-backup-api` service. Follow these steps:

1. Create the gunicorn configuration file at `/etc/pg-backup-api-config.py` with
the following content:

```ini
#Log and error access file
accesslog = "/var/log/barman/barman-api-access.log"
errorlog = "/var/log/barman/barman-api-error.log"

timeout = 60                    # seconds

bind = "localhost:7480"         # By default the service binds on localhost only.
                                # WARNING: the API has no built-in authentication.
                                # Do not bind it to 0.0.0.0 or to any non-local
                                # address unless a reverse proxy enforcing mTLS sits
                                # in front of it. See the `Security` section.
```

2. Create the systemd unit at `/etc/systemd/system/pg-backup-api.service` with
   the following content:

```ini
[Unit]
Description=Postgres Backup API

[Service]
Type=simple
User=barman
Group=barman
ExecStart=/usr/bin/gunicorn -c /etc/pg-backup-api-config.py pg_backup_api.app
Restart=always

[Install]
WantedBy=multi-user.target
```

If you have installed the `pg-backup-api` package, the package installation puts
the service and configuration files in the right place for you.

Once the systemd services are in place, run the following command to enable
`pg-backup-api` startup on machine boot, and immediatelly start it:

```bash
systemctl enable pg-backup-api --now
```

**Note:** by default the `pg-backup-api` service runs on port `7480`. You can
override that behavior by changing the port in `/etc/pg-backup-api-config.py`.

### Changing some defaults

Either manually or running via gunicorn, it's possible to change some defaults by
setting environment variables. We will describe and explain the most important ones
here.

#### Change Barman configuration

`pg-backup-api` by default loads the Barman configuration from `/etc/barman.conf`.
You could override that using `PG_BACKUP_API_BARMAN_CONF`. For example:

```bash
PG_BACKUP_API_BARMAN_CONF=/path/to/my/barman.conf pg-backup-api serve
```

### Verify the app

You can check if the application is up and running by executing this command:

```bash
pg-backup-api status
```

The command returns `"OK"` if the app is up and running.

**Note:** `pg-backup-api status` only probes the TCP address `127.0.0.1`. If you
have configured the service to listen on a Unix domain socket (see the `Security`
section), the command will report the app as unavailable. Query the socket
directly instead:

```bash
curl --unix-socket /run/pg-backup-api/pg-backup-api.sock http://localhost/status
```

## Security

`pg-backup-api` has no built-in authentication or authorization. Anyone who can
reach the API can trigger Barman operations, such as recovery and configuration
changes, so access to it must be restricted at the network or operating system
level.

* **Keep the default binding.** By default the API only listens on `localhost`,
  which prevents remote access. Do not bind it to `0.0.0.0` or to any other
  non-local address without a reverse proxy in front of it.
* **Expose it remotely through a reverse proxy with mTLS.** The proxy handles TLS
  termination and client certificate authentication, and forwards traffic to the
  API. Any proxy that supports client certificate authentication works, such as
  Apache HTTP Server or nginx. The
  [Securing Postgres backup API](https://www.enterprisedb.com/docs/supported-open-source/barman/pg-backup-api/02-securing-pg-backup-api/)
  guide has a step-by-step example using Apache HTTP Server.
* **Optionally restrict local access.** A TCP listener on `localhost` can be
  reached by any local user of the host. To keep the same privilege boundary as
  the Barman CLI, you can make the service listen on a Unix domain socket that
  only the `barman` user (and `root`) can access, as described below.

### Restricting local access with a Unix socket

Access to a Unix domain socket is controlled by the permissions of the socket
file, so the operating system prevents other local users from reaching the API.
This is only available when running through `gunicorn` (see the `Service`
section). The steps below edit the gunicorn configuration file and the systemd
unit described there. If you installed `pg-backup-api` from a package, those files
are already in place. If you installed from source, they are the ones you created
in the `Service` section.

1. In `/etc/pg-backup-api-config.py`, replace the `bind` setting and restrict the
   permissions of the socket file:

```ini
bind = "unix:/run/pg-backup-api/pg-backup-api.sock"
umask = 0o177                   # The socket is created with mode 0600
```

2. In the systemd unit, ask systemd to create the directory of the socket,
   writable only by the `barman` user:

```ini
[Service]
RuntimeDirectory=pg-backup-api
RuntimeDirectoryMode=0700
```

3. Reload systemd and restart the service:

```bash
systemctl daemon-reload
systemctl restart pg-backup-api
```

**Note:** clients must now connect through the socket, for example with
`curl --unix-socket`. If you also use a reverse proxy, the user the proxy runs as
needs access to the socket: use `umask = 0o117` (mode `0660`) and add that user
to the `barman` group, and make the proxy forward to the socket (for nginx,
`proxy_pass http://unix:/run/pg-backup-api/pg-backup-api.sock:/;`). The
[securing guide](https://www.enterprisedb.com/docs/supported-open-source/barman/pg-backup-api/02-securing-pg-backup-api/)
shows the Apache HTTP Server equivalent.

## Testing

The repository contains a `tox.ini` file which declares a set of test
environments that are available.

In the following sub-sections you will find more information about how to
manually run each of the tests. All of them assume you are inside the
`pg_backup_api` folder which can be found in the repository root directory.

**Note:** install `tox` Python module if you don't have it yet in your
environment.

### Lint

You can run the `flake8` linter over the code by running this command:

```bash
tox -e lint
```

It will check the source code, tests, and `setup.py`.

### Dependency checking

You can run the dependency checker `pipdeptree` by running this command:

```bash
tox -e dep
```

It will print the tree of Python modules used by `pg-backup-api`, which can be
helpful in solving conflicts..

### Unit tests

You can run unit tests by running this command:

```bash
tox -m test
```

It will run unit tests using `pytest` module and `pytest-cov` plugin for
coverage report.

**Note:** the command will take care of running the tests using all Python
versions which are supported by `pg-backup-api` and that are available in your
environment.

### Static type checking

You can run the static type checker `pyright` over the source code by running
this command:

```bash
tox -m type
```

**Note:** the command will take care of running the static type checker using
all Python versions which are supported by `pg-backup-api` and that are
available in your environment.
