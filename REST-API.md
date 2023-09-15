# REST API of the SWTbahn Server
The organisation of the API is based on the functionalities needed by different user roles: administrator, controller, driver, uploader, and monitor.
The API end points are defined in the `main` function of the [`server.c`](https://github.com/uniba-swt/swtbahn-cli/blob/master/server/src/server.c) file.

## Administrator
Maintain overall control of a railway platform at all times.

## Controller
Select and control the track layout (points and signals) of a railway platform.

## Driver
Select and drive a train that is on a railway platform.

## Upload


## Monitor
Provide real-time state information of a railway platform.


