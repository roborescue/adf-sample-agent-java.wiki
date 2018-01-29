# Message Manager

We extend the `MessageManager` module by using `ChannelSubscriber` and `MessageCoordinator` modules. `ChannelSubscriber` defines subscribe interface where the teams makes call to the `MessageManager.subscribeToChannels` method. `MessageCoordinator` defines coordinate interface. We changed the coordinate interface to fill the messages to the appropriate channels according to their priority. If you would like to add your own ChannelSubscriber and MessageCoordinator, you need to change the following configs:

    MessageManager.PlatoonChannelSubscriber : adf.sample.module.comm.SampleChannelSubscriber
    MessageManager.CenterChannelSubscriber : adf.sample.module.comm.SampleChannelSubscriber

    MessageManager.PlatoonMessageCoordinator : adf.sample.module.comm.SampleMessageCoordinator
    MessageManager.CenterMessageCoordinator : adf.sample.module.comm.SampleMessageCoordinator`

## ADF Communication
ADF communication has 11 different type of agents that is exchanged between agents. These messages have two categories; information messages and command messages.

1. Information messages: `MessageBuilding`, `MessageCivilian`, `MessageRoad`, `MessageAmbulanceTeam`, `MessageFireBrigade`, `MessagePoliceForce`.
2. Command messages: `CommandAmbulance`, `CommandFire`, `CommandPolice`, `CommandScout`, `MessageReport`.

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

## Sample Channel Subscriber
SampleChannelSubscriber module provides subscribe interface. Using that interface, you can subscribe any number of channels at any time. SampleChannelSubsciber module subscribes only once at the beginning of the simulation. The module first gets the number of channels that the agent can subscribe and choose an index based on the agent type. With this algorithm
* if there is 1 radio channel, all the agents will subscribe to this channel, 
* if there are 2 radio channels, FireBrigade, FireStation, AmbulanceTeam, and AmbulanceCentre will subscribe to first channel and PoliceForce and PoliceOffice will subscribe to the second channel.
* if there are 3 radio channels, FireBrigade and FireStation will subscribe to the first channel, PoliceForce and PoliceOffice will subscribe to the second channel, and AmbulanceTeam, and AmbulanceCentre will subscribe to the third channel.

If the agents can subscribe more than one channel, we first subscribe all different types of agents to the available channels, with the same order we assign remaining channels for the second or third channels. If we finished the available channels, we assign channels starting from the first one. For example, if there are 4 radio channels and the agents can subscribe to 2 channels, `FireBrigade` and `FireStation` will subscribe to the first and forth channel. `PoliceForce`, and `PoliceOffice` will subscribe to first and second channel. `AmbulanceCentre` and `AmbulanceTeam` will subscribe to second and third channel.
The order of the assignment is as follows:
1. `FireBrigade` / `FireStation`
2. `PoliceForce` / `PoliceOffice`
3. `AmbulanceTeam` / `AmbulanceCentre`

For details refer to `SampleChannelSubscriber.getChannelNumber`
