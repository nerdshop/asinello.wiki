# Protokoll
Wir verwenden MQTT als Basisprotokoll.

# Summary
| Topics                          | Content       | Retained | Explanation                                                    |
| ------------------------------- | ------------- | -------- | -----------------------------------                            |
| /players/_playernumber_/aliv    | true/false    | yes      | Availability of player, false is set bei LWT                   |
| /players/_playernumber_/name     | _string_    | yes      | Name of the player                  |
| /players/_playernumber_/ball/drop | number     | no       | Referee gives ball player. Number might be a special secret |
| /players/_playernumber_/ball/catched | number     | no       | Player received ballball player. Number might be a special secret |
| /players/_playernumber_/ball/throw | number     | no       | Try to give ball to player number. Number is number of the player |
| /players/_playernumber_/ball    | true/false    | yes      | State if the bomb is at player                                 |

# Sequence Charts

## Connection
The connection of each player can be seen via the topic `/players/<playernumber>/alive`.
Each player has to publish `true` to topic `/players/<playernumber>/alive`. To also inform players connecting later, the message should be send retained.

In addition, the player has to set the _Last Will and Testament_ (LWT) message `/players/<playernumber>/alive:false`, so the broker sends this message on disconnection.

[Sequence Diagram](https://sequencediagram.org/index.html?presentationMode=readOnly#initialData=C4S2BsFMAIHkDtwnpA9LAZhpLoDkB7UDEAYwENQD4AoGgB3ICdRSRH5hoBZAgZwCOAVzDACDZq3blO0AMJJInAIISWZabIUglwAEJ1egkcDEAeALTbdygFyprK1OSQA3SLejAmQyDSPCogQWAHyO+vbhys5uHl4+fvBEMATuTPKKKrbh0MrQACYgfKTUKKTAfDT5kHzeBACe5BjAkOlRNHyMpH6G-IGmwWGZEQ7D0S4g7p4YLnwwABQAMuS1AOog4OAAlEA)


## Throw ball

[Sequence Diagram](https://sequencediagram.org/index.html?presentationMode=readOnly#initialData=C4S2BsFMAIBUCcCGA7AzgM0vaAjA9gLY4BQxADovKAMYgXLDQCyeqAjgK5jB7mU10UjAEqRM8SJD5UQteowAK4RAE8s0AAwBGaQPnQlq9RoBMpQ2uzaAtAD4W7LsB4AuAPRlll1G+1uciODgbsAAFvB4AO4ummYOnNx4dqLiku6eRvA+fgFBIeFRMabEKViSdvFOrh5eWNkm-oHBACYRZDHA8BxSlYl2FsYm6bVZvg25LW0dXVIDViYVrAnOeMOZ9Y151IjA1KGQzdPdxL0ryWJlkGveY5vB27v7h9Cdx6USkIuOidd1vlp3GLoQKoHpLKpJWxzTRaX6jHJNIEgsHfM5QkaxOHZAETJHgUElC4fL7LaoZG6mQEvGYncF9dGZGFY2646nHU48foY0zMyms15SIA)
