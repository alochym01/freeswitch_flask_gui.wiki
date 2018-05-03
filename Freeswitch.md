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
4. Dial-plan

5. Mod_lua
```
<configuration name="lua.conf" description="LUA Configuration">
  <settings>
    <param name="xml-handler-script" value="directory.lua"/>
    <param name="xml-handler-bindings" value="directory"/>
  </settings>
</configuration>
```
6. mod_hash
- using vars.xml
```<X-PRE-PROCESS cmd="set" data="max_calls=1"/>```
7. mod_callcenter
8. Mod_event_socket