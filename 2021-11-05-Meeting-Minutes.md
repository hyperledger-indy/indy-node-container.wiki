2021-11-05 Indy Docker Container WG  Meeting #21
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

- :ballot_box_with_check: GS1Germany Node is running on our Ubuntu16 + Node Controller
  - restart to be tested hopefully today
- Upstream contribution -> show our setup in contributors meeting on 2021-11-23 
  - Until then: polish READMEs etc!
  - Advertise on 2021-11-09
- :black_square_button: Node Upgrade Functionality: https://github.com/IDunion/indy-node-container/issues/59
  - Essentially extract `docker-compose pull && docker-compose up -d` docker scripts to node controller upgrade shell script


### :warning: Fixing current images
- https://github.com/IDunion/indy-node-container/issues/38
- Meeting on 02.11. at 9:00+01:00 -> Test Setup -> https://github.com/IDunion/indy-node-container/pull/58
  - Could not reproduce the write consensus problem (mixed ledger up and running)
- Cristian discovered that the Ubuntu16 container is running libsodium18 (1.0.8) and the others are running libsodium23 :warning: :tada: 
  - Write consensus problem reproducible with similar setup to https://github.com/IDunion/indy-node-container/pull/58



### Security
The node keys handling is currently sub optimal (env variable). Should be improved to e.g. file based setup: https://github.com/IDunion/indy-node-container/issues/52

- Cristian already has a nice setup elsewhere and offers to port it
  - https://github.com/internet-sicherheit/sovrin-container

### Release automation / Scans
- https://github.com/IDunion/indy-node-container/issues/46
- Add Slack bot
- Who wants to do this?


### Indy-Test-Automation
- [Issue#102: Indy Node system tests depend on the Sovrin package](https://github.com/hyperledger/indy-test-automation/issues/102) 
    - Improve our own testing!


### Helm Charts

- Niclas sends current state to Guido
- Close old PR


Next Meeting
----------------

- Weekly Fri 9:15-10:00 (UTC+1)

