# Protokoll
Wir verwenden MQTT als Basisprotokoll.

# Summary
| Topics                        | Content       | Retained | Explanation                                  |
| ----------------------------- | ------------- | -------- | ----------------------------------- |
| /clients/_clientname_/alive   | true/false    | yes      | Availability of client, false is set bei LWT |

# Sequence Charts

## Connection
The connection of each client can be seen via the topic `/clients/<clientname>/alive`.
Each client has to publish `true` to topic `/clients/<clientname>/alive`. To also inform clients connecting later, the message should be send retained.

In addition, the client has to set the _Last Will and Testament_ (LWT) message `/clients/<clientname>/alive:false`, so the broker sends this message on disconnection.

[Sequence Diagram](https://sequencediagram.org/index.html?presentationMode=readOnly#initialData=C4S2BsFMAIHkDtwnpA9LAZhpLoDkB7UDEAYwENQD4AoGgB3ICdRSRH5hoBZAgZwCOAVzDACDZq3blO0AMJJInAIISWZabIUglwAEJ1egkcDEAeALTbdygFyprK1OSQA3SLejAmQyDSPCogQWAHyO+vbhys5uHl4+fvBEMATuTPKKKrbh0MrQACYgfKTUKKTAfDT5kHzeBACe5BjAkOlRNHyMpH6G-IGmwWGZEQ7D0S4g7p4YLnwwABQAMuS1AOog4OAAlEA)


## Drop bomb
[Sequence Diagram](https://sequencediagram.org/index.html?presentationMode=readOnly#initialData=C4S2BsFMAIBUCcCGA7AzgM0vaAjA9gLY4BQxADovKAMYgXLDQCyeqAjgK5jB7mU10UjAMLgQkBgEE+VELXoixE4ACFSLdl2A8APAFpR4qQC4A9IeUrT+IqYAm8PGWPRqeDgzt4A7smIbObjw9AD4LBhUzcNVrQhx7R2dXd08fPwCtXQMlCKicmJscF2B4Dkh-VkDtPH1oyTyjYElYohd0RHBUcqA)
