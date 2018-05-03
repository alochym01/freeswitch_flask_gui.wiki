# The goal of repository
- There are many GUI for freeswitch as a backend. This project is using for my free time freeswitch GUI
## Network Topology
```
           ++++++++++++++    ++++++++++++++    ++++++++++++++
 client -->| freeswitch |--> | lua script |--> |Postgres SQL|
           ++++++++++++++    ++++++++++++++    ++++++++++++++
                                   |
                                   v
                             ++++++++++++++
                             |redis(cache)|
                             ++++++++++++++
```
## All Components
1. using CentOS 7
2. [Postgres SQL](https://github.com/alochym01/freeswitch_flask_gui/wiki/Postgres-SQL)
3. [Redis]()
4. [Lua](https://github.com/alochym01/freeswitch_flask_gui/wiki/Lua)
5. [Freeswitch](https://github.com/alochym01/freeswitch_flask_gui/wiki/Freeswitch)
6. [Flask](https://github.com/alochym01/freeswitch_flask_gui/wiki/Flask)