MCT uses <a href="https://leafletjs.com/">LeafletJS</a> to provide the map UI and interaction options.  Behind the scenes, a number of public MCT functions are available to consume from within JavaScript that allow you to interact with the Op and various aspects.

These functions are currently being developed and tested, some of which already available include:
* \<Task\>ModeChange_AddWaypoint(bool) - Enable to allow click to place waypoint
* \<Task\>ModeChange_AddBefore(bool) - Enable adding the waypoint before the currently selected WP
* \<Task\>ModeChange_ToggleBulls(bool) - Enable the placement of Bullseye instead of Waypoint
* \<Task\>MoveWaypoint(double, double, double, double, double) - Move a waypoint with the current position to the new position.  Optionally provide ground height (elevation).
* \<Task\>WaypointSelectedFromMap(double, double) - The waypoint with the provided coordinates should be set as the currently selected

**Note: Some or all of these are subject to change as this feature gets polished**

<br />

**CAUTION:  Use third-party / custom MCT Routes at your own risk - allowing code you do not trust to run is never a good idea!**


