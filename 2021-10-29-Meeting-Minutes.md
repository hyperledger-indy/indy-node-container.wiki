2021-10-29 Indy Docker Container WG  Meeting #20
=========================

Attendance
-----------

- Sebastian (EECC)
- Cristian (IFIS)
- Robin (IFIS)
- Niclas (Spherity)
- Guido (MGM)



In Progress
-----------

### Node Controller

- Node Controller already in use?
- Our current setup ( https://github.com/IDunion/indy-node-container/tree/main/run ) does not include the node controller
- Started working on this -> https://github.com/IDunion/indy-node-container/issues/53


### Fixing current images :warning: 
- https://github.com/IDunion/indy-node-container/issues/38
- Meeting this week to tackle the issue postponed to next week: 02.11. at 9:00+01:00

### Security
The node keys handling is currently sub optimal (env variable). Should be improved to e.g. file based setup: https://github.com/IDunion/indy-node-container/issues/52

- Cristian already has a nice setup elsewhere and offers to port it

### Release automation / Scans
- https://github.com/IDunion/indy-node-container/issues/46
- Add Slack bot
- Who wants to do this?


### Indy-Test-Automation
- [Issue#102: Indy Node system tests depend on the Sovrin package](https://github.com/hyperledger/indy-test-automation/issues/102) 
    - Improve our own testing!


Next Meeting
----------------

- Weekly Fri 9:15-10:00

