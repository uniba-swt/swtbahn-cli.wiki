# REST API of the SWTbahn Server
The organisation of the API is based on the functionalities needed by different user roles: admin, controller, driver, upload, and monitor.
The API end points are defined in the `main` function of the [`server.c`](https://github.com/uniba-swt/swtbahn-cli/blob/master/server/src/server.c) file.

## admin
Maintain overall control of a railway platform at all times.

## controller
Select and control the track layout (points and signals) of a railway platform.

## driver
Select and drive a train that is on a railway platform.

## upload


## monitor
Provide real-time state information of a railway platform.


