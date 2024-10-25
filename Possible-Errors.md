# Physical

## Shortcircuit (need manual Intervention)
* Start the train at one destination
* Grab manually another train and create a shortcurcuit when the train (which drives the route) is near the destination


## Speed overwrite (Game Client)
When using the GameClient of the driver game, you can overwrite the emergency brake.

Steps for reproducing:
1. Open the game client
2. Select a train for driving
3. Select a destination
4. Set speed (here you can change speed overtime)
5. Dont stop the train even it arrived the destination.
6. Try to change speed while arriving the final segment of the route.

Expected Behaviour:
7. Trains stops triggered by the emergency break.

Possible Errors:
7.1A Train get stopped by emergency break.
7.1B Train starts (maybe event doesnt stop) driving.

Notes:
* best replication method is a autoclicker with a interval of 15 ms.