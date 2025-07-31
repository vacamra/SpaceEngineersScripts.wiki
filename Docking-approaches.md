Use the DockingApproachReporter script on the target ship

Example Connector configuration
```
[AutoDock]
Name=My Name
Up=Up
Left=Forward

[DockingApproach FromAbove]
Waypoints=
|10,0,100,20
|10,0,0,10
|2,0,0,2

[DockingApproach FromBelow]
Waypoints=
|10,0,-100,20
|10,0,0,10
|0,0,0,2
```

The [AutoDock] configuration section is necessary to enable the connector to be reported. The Name parameter is used just for display purposes on the docked ship. Up and Left mark which way, compared to any random cockpit in the ship, the up and left of the connector is meant to be (relevant for the waypoints afterwards). E.g. for connector facing right of the ship, its left would be the forward of the whole ship), and its up would be the up of the ship.

There can be any amount of [DockingApproach whatever you want it named] sections, each contains a list of waypoints, which are 4 numbers:
- Distance outward from the connector
- Distance to the left of the connector (as configured by the Left parameter in [AutoDock] section)
- Distance upward of the connector (as configured by the Up parameter in [AutoDock] section)
- Max speed allowed for the approach towards that waypoint

The distances may be negative.
