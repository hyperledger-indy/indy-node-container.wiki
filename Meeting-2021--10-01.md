2021-10-01 Indy Docker Container WG  Meeting #17
=========================

Attendance
-----------

- Sebastian (EECC)
- Patrick (TUB)
- Guido (MGM)
- Niclas (Spherity)


Discussion
----------

### Fixing current images
- Most important issue (Sebastian's opinion) https://github.com/IDunion/indy-node-container/issues/38
- Try the new debs at https://hyperledger.jfrog.io/ui/native/indy
  - Ubuntu 16
  - Ubuntu 20


### Release automation / Scans
- automated release nodes, in particular: Link to latest image build
- nightly builds?
- Goal: React to upstream fixed vulnerabilities -> https://github.com/IDunion/indy-node-container/issues/46
- Conclusion: Not now. -> Continue discussion when Robin is back

- Reaction to Scans https://github.com/IDunion/indy-node-container/issues/46
  - Slack Bot would be nice


### Indy-Test-Automation
- [Issue#102: Indy Node system tests depend on the Sovrin package](https://github.com/hyperledger/indy-test-automation/issues/102) 
    - Last weeks impression: Broken beyond repair
    - Improve our own testing!


### Node Control
- [Issue#8: node_controller currently not runnning](https://github.com/IDunion/indy-node-container/issues/8) 
    - Cristian has created a Node Controller in a separate Container mounting the docker socket. He will create a PR


### Branch protection
For now:
- Master Protected
- 1 Approval + Checks required


### Helm Charts
- WIP Niclas
- Send current state to Guido in some channel for collab


Next Meeting
----------------

- Weekly Fri 9:15-10:00
