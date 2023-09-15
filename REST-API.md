# REST API of the SWTbahn Server
The organisation of the API is based on the functionalities needed by different user roles: administrator, controller, driver, uploader, and monitor. The API end points are defined in the `main` function of the [`server.c`](https://github.com/uniba-swt/swtbahn-cli/blob/master/server/src/server.c) file. Note that all API calls return an HTTP response.

## Administrator
Maintain overall control of a railway platform at all times.

* `/admin/startup`: Start up the digital railway control boards and initialises the railway components (e.g., points, signals, trains) to defaults.
  * No arguments.
  * No return value.
* `/admin/shutdown`: Release all grabbed trains and shuts down the digital railway control boards.
  * No arguments.
  * No return value.
* `/admin/set-track-output`: Set the power state of all track outputs.
  * Arguments:
    * `state`: An integer, `0` (off), `1` (stop), `2` (soft_stop), or `3` (go), of the requested power state of all track output.
  * No return value.
* `/admin/set-verification-option`: Set whether plugins will be verified upon upload.
  * Arguments:
    * `verification-option`: `true` (enable) or `false` (disable).
  * No return value.
* `/admin/set-verification-url`: Set the URL of the verification server to use for verification on upload.
  * Arguments:
    * `verification-url`: A string of the URL.
  * No return value.
* `/admin/release-train`: Release a grabbed train.
  * Arguments:
    * `train`: A string of the train's name.
  * No return value.
* `/admin/set-dcc-train-speed`: Set the DCC speed step of a train.
  * Arguments:
    * `train`: A string of the train's name.
    * `speed`: An integer (0 to 126) of the requested DCC speed step.
    * `track-output`: A string of the master BiDiB digital control board to broadcast the requested DCC speed step.
  * No return value.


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
