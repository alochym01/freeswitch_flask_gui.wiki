# The goal of repository
- There are many GUI for freeswitch as a backend. This project is using for my free time freeswitch GUI
## Network Topology
```
           ++++++++++++++    ++++++++++++++    |--> redis (cached only)
 client -->| freeswitch |--> | lua script |--> |
           ++++++++++++++    ++++++++++++++    |--> postgres sql DB
```
## Operation System
- using CentOS 7
## Postgres SQL
- version 9.6
### Install Postgres SQL
1. yum install -y epel-release
2. yum install -y https://download.postgresql.org/pub/repos/yum/9.6/redhat/rhel-7-x86_64/pgdg-centos96-9.6-3.noarch.rpm
3. yum install -y postgresql96-server
### Postgres SQL Configuration
1. Initialize
- /usr/pgsql-9.6/bin/postgresql96-setup initdb
2. Configuration Postgres SQL config file
- vi /var/lib/pgsql/9.6/data/pg_hba.conf
```
# TYPE  	DATABASE	USER		ADDRESS		METHOD
# "local" is for Unix domain socket connections only
local		all             all                     	ident
# IPv4 local connections:
host    	all             all       	127.0.0.1/32   	md5
```
3. Startup
- systemctl start postgresql-9.6.service
4. Start up at boot time
- systemctl enable postgresql-9.6.service
5. Common CLI
- Create user
  + postgres# CREATE USER "freeswitch" WITH PASSWORD 'password';
- Create database
  + postgres# CREATE DATABASE freeswitch;
- Grant privileges
  + postgres# grant all privileges on database freeswitch to freeswitch;
- Testing login to Postgres SQL
  + [hadn@localhost ~]$ psql -d freeswitch -U freeswitch -W -h 127.0.0.1
## Redis
- version 4.0
## Lua
- version 5.1
- luarocks package manager
  + [lua redis](https://github.com/nrk/redis-lua)
### install luarocks and packages dependancy
1. yum install -y gcc lua-devel
2. yum install -y luarocks
3. luarocks install redis-lua
## Freeswitch
- version 1.6.20
### Install Freeswitch
1. install freeswitch repo
- yum install -y http://files.freeswitch.org/freeswitch-release-1-6.noarch.rpm
2. Install freeswitch and packages dependancy
- yum install -y freeswitch-config-vanilla freeswitch-lua freeswitch-codec-opus freeswitch-sounds-music-8000 freeswitch-sounds-en-us-callie-8000
### Freeswitch Configuration
1. Startup
- systemctl start freeswitch.service
2. Start up at boot time
- systemctl enable freeswitch.service
3. Shutdown firewalld and disable firewalld
- systemctl stop firewalld
- systemctl disable freeswitch.service
4. Mod_lua
```
<configuration name="lua.conf" description="LUA Configuration">
  <settings>
    <param name="xml-handler-script" value="directory.lua"/>
    <param name="xml-handler-bindings" value="directory"/>
  </settings>
</configuration>
```
5. mod_hash
- using vars.xml
```<X-PRE-PROCESS cmd="set" data="max_calls=1"/>```
6. mod_callcenter
7. Mod_event_socket
8. switch.conf.xml
```
<configuration name="switch.conf" description="Core Configuration">
  <cli-keybindings>
    <key name="1" value="help"/>
    <key name="2" value="status"/>
    <key name="3" value="show channels"/>
    <key name="4" value="show calls"/>
    <key name="5" value="sofia status"/>
    <key name="6" value="reloadxml"/>
    <key name="7" value="console loglevel 0"/>
    <key name="8" value="console loglevel 7"/>
    <key name="9" value="sofia status profile internal"/>
    <key name="10" value="sofia profile internal siptrace on"/>
    <key name="11" value="sofia profile internal siptrace off"/>
    <key name="12" value="version"/>
  </cli-keybindings> 
  
  <settings>
    <param name="colorize-console" value="true"/>
    <param name="dialplan-timestamps" value="false"/>
    <param name="max-db-handles" value="50"/>
    <param name="db-handle-timeout" value="10"/>
    <param name="max-sessions" value="1000"/>
    <param name="sessions-per-second" value="30"/>
    <param name="loglevel" value="debug"/>
    <param name="mailer-app" value="sendmail"/>
    <param name="mailer-app-args" value="-t"/>
    <param name="dump-cores" value="yes"/>
    <param name="rtp-enable-zrtp" value="false"/>
  </settings>
</configuration>
```
## Flask
- python 3.6.4
- version 0.12
- gunicorn 19.8.1
### Install flask and packages dependancy
1. [Install pyenv installer](https://github.com/pyenv/pyenv-installer)
2. [Install pyenv](https://github.com/pyenv/pyenv)
3. Install flask
- pip install Flask Flask-Migrate Flask-DebugToolbar Flask-Login Flask-SQLAlchemy psycopg2-binary Flask-WTF gunicorn
4. Using flask, gunicorn, nginx and systemd
- systemd
```
[Unit]
Description = Flask GUI for Freeswitch
After = network.target
After = postgresql-9.6.service

[Service]
PermissionsStartOnly = true
PIDFile = /run/flask_app/flask_app.pid
User = hadn
Group = hadn
WorkingDirectory = /mnt/fs_gui
ExecStartPre = /bin/mkdir /run/flask_app
ExecStartPre = /bin/chown -R hadn:hadn /run/flask_app
ExecStart = /home/hadn/.local/share/virtualenvs/flask_large_admin_gui-EPTiH8UD/bin/gunicorn freeswitch:app -b 127.0.0.1:8000 -w 4 --pid /run/flask_app/flask_app.pid
ExecReload = /bin/kill -s HUP $MAINPID
ExecStop = /bin/kill -s TERM $MAINPID
ExecStopPost = /bin/rm -rf /run/flask_app
PrivateTmp = true

[Install]
WantedBy = multi-user.target
```
- nginx
```
server {
    # listen on port 80 (http)
    listen 80;
    server_name _;
    location / {
        # redirect any requests to the same URL but on https
        return 301 https://$host$request_uri;
    }
}
server {
    # listen on port 443 (https)
    listen 443 ssl;
    server_name _;

    # location of the self-signed SSL certificate
    ssl_certificate /home/ubuntu/microblog/certs/cert.pem;
    ssl_certificate_key /home/ubuntu/microblog/certs/key.pem;

    # write access and error logs to /var/log
    access_log /var/log/microblog_access.log;
    error_log /var/log/microblog_error.log;

    location / {
        # forward application requests to the gunicorn server
        proxy_pass http://localhost:8000;
        proxy_redirect off;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    location /static {
        # handle static files directly, without forwarding to the application
        alias /mnt/fs_gui/flask_app/static;
        expires 30d;
    }
}
```