# REST API of the SWTbahn Server
The organisation of the API is based on the functionalities needed by different user roles: administrator, controller, driver, uploader, and monitor.
The API end points are defined in the `main` function of the [`server.c`](https://github.com/uniba-swt/swtbahn-cli/blob/master/server/src/server.c) file.


## Administrator
Maintain overall control of a railway platform at all times.

* `/admin/startup`: Starts up the digital railway control boards and initialises the railway components (e.g., points, signals, trains) to defaults.
  * Arguments:
    * ...
  * Returns:
    * ...
* `/admin/shutdown`: 
* `/admin/set-track-output`: 
* `/admin/set-verification-option`: 
* `/admin/set-verification-url`: 
* `/admin/release-train`: 
* `/admin/set-dcc-train-speed`: 


## Controller
Select and control the track layout (points and signals) of a railway platform.

* `/controller/release-route`: 
* `/controller/set-point`: 
* `/controller/set-signal`: 
* `/controller/set-peripheral`: 
* `/controller/get-interlocker`: 
* `/controller/set-interlocker`: 
* `/controller/unset-interlocker`: 


## Driver
Select and drive a train that is on a railway platform.

* `/driver/grab-train`: 
* `/driver/release-train`: 
* `/driver/request-route`: 
* `/driver/request-route-id`: 
* `/driver/direction`: 
* `/driver/drive-route`: 
* `/driver/set-dcc-train-speed`: 
* `/driver/set-calibrated-train-speed`: 
* `/driver/set-train-emergency-stop`: 
* `/driver/set-train-peripheral`: 


## Upload
Upload, process, and manage external files.

* `/upload/engine`: 
* `/upload/refresh-engines`: 
* `/upload/remove-engine`: 
* `/upload/interlocker`: 
* `/upload/refresh-interlockers`: 
* `/upload/remove-interlocker`: 


## Monitor
Provide real-time state information of a railway platform.

* `/monitor/trains`: 
* `/monitor/train-state`: 
* `/monitor/train-peripherals`: 
* `/monitor/track-outputs`: 
* `/monitor/points`: 
* `/monitor/signals`: 
* `/monitor/point-aspects`: 
* `/monitor/signal-aspects`: 
* `/monitor/segments`: 
* `/monitor/reversers`: 
* `/monitor/peripherals`: 
* `/monitor/verification-option`: 
* `/monitor/verification-url`: 
* `/monitor/granted-routes`: 
* `/monitor/route`: 
* `/monitor/debug`: 
* `/monitor/debug_extra`: 
