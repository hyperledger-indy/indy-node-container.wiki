2021-10-08 Indy Docker Container WG  Meeting #18
=========================

Attendance
-----------

- Sebastian (EECC)
- Patrick (TUB)
- Guido (MGM)
- Cristian (IFIS)



Discussion
----------

### Node Control
- [Issue#8: node_controller currently not runnning](https://github.com/IDunion/indy-node-container/issues/8) 
    - Cristian has created a Node Controller in a separate Container mounting the docker socket. 
    - https://github.com/IDunion/indy-node-container/pull/47 :heavy_check_mark: 
- Next steps: https://github.com/IDunion/indy-node-container/issues/49


### Fixing current images
- https://github.com/IDunion/indy-node-container/issues/38
- Same state as last week


### Release automation / Scans
- https://github.com/IDunion/indy-node-container/issues/46
- Continue discussion when Robin is back


### Indy-Test-Automation
- [Issue#102: Indy Node system tests depend on the Sovrin package](https://github.com/hyperledger/indy-test-automation/issues/102) 
    - Improve our own testing!



### Branch protection
For now:
- Master Protected
- 1 Approval + Checks required
- No signing required for now
- :heavy_check_mark: 


### Helm Charts
- WIP Niclas
- Send current state to Guido in some channel for collab
- Talk to Cristian about podman <-> Kubernetes setup yml exchange


Next Meeting
----------------

- Weekly Fri 9:15-10:00
  - Sebastian is not available on 2021-10-15. Skip?
