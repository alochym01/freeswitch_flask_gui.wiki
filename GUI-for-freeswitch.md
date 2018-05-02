# The goal of repository
- There are many GUI for freeswitch as a backend.
- This project is using for my freeswitch GUI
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
## Redis
- version 4.0
## Lua
- version 5.1
- luarocks package manager
  + [lua redis](https://github.com/nrk/redis-lua)
## Freeswitch
- version 1.6.20
### Install Freeswitch
1. 
