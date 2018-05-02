# The goal of repository
- There are many GUI for freeswitch as a backend.
- This project is using for my freeswitch GUI
## Network Topology
```
           ++++++++++++++    ++++++++++++++    |--> redis (cached only)
 client -->| freeswitch |--> | lua script |--> |
           ++++++++++++++    ++++++++++++++    |--> postgres sql DB
```
