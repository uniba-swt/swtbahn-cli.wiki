# Physical

## Shortcircuit (caused by manual Intervention)
When a shortcircuit occurs while a train is driving a route, the train might not stop at the destination signal.

Steps for reproducing:  
1. Select one train.
2. Select one route.
3. Start the train.
4. Grab another train.
5. Wait until the train is nearly at the destination signal.
6. Cause a shortcircuit by putting the train into a wrong switched point.

Expected Behaviour:  
7. (Driving) Train stops at destination.

Possible Error:  
7.A1 (Driving) Train continues to drive, i.e., the train doesn't stop at the destination signal.  
7.A2 Controlling the Train could be possible but not really stable reproducible until a complete system reboot (software restart) has be done.   


## Speed overwrite (Game Client)
When using the GameClient of the driver game, you can overwrite the emergency brake.

Steps for reproducing:
1. Open the game client.
2. Select a train for driving.
3. Select a destination.
4. Set speed (here you can change speed over time).
5. Don't stop the train in front of the destination signal (as one would usually do).
6. While arriving and driving past the destination signal, repeatedly press a speed button except for the stop button.

Expected Behaviour:  
7. Trains stops triggered by the emergency breaks because the destination signal was driven past.

Possible Errors:  
7.A1 Train keeps driving after passing the destination signal.

Notes:  
* best replication method is a autoclicker with a interval of 15 ms.