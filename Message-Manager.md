# Message Manager

We extend the `MessageManager` module by using `ChannelSubscriber` and `MessageCoordinator` modules. `ChannelSubscriber` defines subscribe interface where the teams makes call to the `MessageManager.subscribeToChannels` method. `MessageCoordinator` defines coordinate interface. We changed the coordinate interface to fill the messages to the appropriate channels according to their priority.

## ADF Communication
ADF communication has 11 different type of agents that is exchanged between agents. These messages have two categories; information messages and command messages.

1. Information messages: `MessageBuilding`, `MessageCivilian`, `MessageRoad`, `MessageAmbulanceTeam`, `MessageFireBrigade`, `MessagePoliceForce`.
2. Command messages: `CommandAmbulance`, `CommandFire`, `CommandPolice`, `CommandScout`, `MessageReport`.,,

The agents can send any message to any channel if the total number of messages sent to that channel does not exceed the bandwidth of the channel for that agent. However, the agents are limited by the number of channels they can subscribe according to the scenario. 

Although every message and message type can be sent to every agent, some message types are not processed by the some agent types. All types of information messages are sent and received by every agent type, but they are not used in the decision making of the certain agents. We list the message types and the agent type that sends and listens that particular message type as follows:
* `MessageBuilding` is **sent** by `FireBrigade`, `AmbulanceTeam`, and `PoliceForce` **listened** by `FireStation` and `FireBrigade`.
* `MessageCivilian` is **sent** by `FireBrigade`, `AmbulanceTeam`, and `PoliceForce` **listened** by `AmbulanceCentre` and `AmbulanceTeam`.
* `MessageRoad` is **sent** by `FireBrigade`, `AmbulanceTeam`, and `PoliceForce` **listened** by `PoliceOffice`, `PoliceForce`, `FireBrigade`, and `AmbulanceTeam`.
* `MessageFireBrigade` is **sent** by `FireBrigade` **listened** by `FireStation`, `AmbulanceCentre`, and `PoliceForce`.
* `MessagePoliceForce` is **sent** by `PoliceForce` **listened** by `AmbulanceCentre`, `PoliceOffice`, and `PoliceForce`.
* `MessageAmbulanceTeam` is **sent** by `AmbulanceTeam` **listened** by `AmbulanceCentre`, and `PoliceForce`.

* `CommandAmbulanceTeam` is **sent** by `AmbulanceCentre` **listened** by `AmbulanceTeam`.
* `CommandFire` is **sent** by `FireStation` **listened** by `FireBrigade`.
* `CommandPolice` is **sent** by `PoliceOffice` **listened** by `PoliceForce`.
* `CommandScout` is **sent** by one of the center agents **listened** by the platoon agent based on its type.
* `MessageReport` is **sent** by one of the platoon agents **listened** by the center agent based on its type.

Because of this distribution of messages, sample channel subscriber subscribes different channel for every agent type. The sample message coordinator module pushes messages to the correct channel based on the message type. For example, if we have a `RoadMessage` in the message list, we push this message to all types of agents' channels since all three types of agents listen that message type. Therefore, we decide on the channel of the message, based on the listeners of that message.

Therefore, if you use the SampleChannelSubscriber and SampleMessageCoordinator modules, your code should work same way. However, if your team is running with scenario having more than one communication channel, the behavior of your code may change since the message manager will utilize that channel too.