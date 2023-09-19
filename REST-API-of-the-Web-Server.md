The organisation of the API is based on the functionalities needed by different user roles: administrator, controller, driver, uploader, and monitor. The API end points are defined in the `main` function of the [`server.c`](https://github.com/uniba-swt/swtbahn-cli/blob/master/server/src/server.c) file. Note that all APIs called using [HTTP POST methods](https://www.w3schools.com/python/ref_requests_post.asp), whose parameters may include `data` and `files`. All APIs return an HTTP response, e.g., `OK` or `HTTP_BAD_REQUEST`.

## Administrator
Maintain overall control of a railway platform at all times.

* `/admin/startup`: Start up the digital railway control boards and initialises the railway components (e.g., points, signals, trains) to defaults.
  * No parameters.
  * No return value.
* `/admin/shutdown`: Release all grabbed trains and shuts down the digital railway control boards.
  * No parameters.
  * No return value.
* `/admin/set-track-output`: Set the power state of all track outputs.
  * Data parameters:
    * `state`, integer: `0` (off), `1` (stop), `2` (soft_stop), or `3` (go) for the requested power state of all track output.
  * No return value.
* `/admin/set-verification-option`: Set whether plugins will be verified upon upload.
  * Data parameters:
    * `verification-option`, Boolean: `true` (enable) or `false` (disable).
  * No return value.
* `/admin/set-verification-url`: Set the URL of the verification server to use for verification on upload.
  * Data parameters:
    * `verification-url`, string: The verification server URL.
  * No return value.
* `/admin/release-train`: Release a grabbed train.
  * Data parameters:
    * `train`, string: The train's name.
  * No return value.
* `/admin/set-dcc-train-speed`: Set the DCC speed step of a train.
  * Data parameters:
    * `train`, string: The train's name.
    * `speed`, integer: The requested DCC speed step between `0` and `126`, inclusive.
    * `track-output`, string: The name of the digital railway control board to broadcast the requested DCC speed step.
  * No return value.


## Controller
Select and control the track layout (points and signals) of a railway platform.

* `/controller/release-route`: Release a route.
* `/controller/set-point`: Set the aspect of a point.
* `/controller/set-signal`: Set the aspect of a signal.
* `/controller/set-peripheral`: Set the aspect of a peripheral.
* `/controller/get-interlocker`: Get the name of the interlocker in use.
* `/controller/set-interlocker`: Set an interlocker to use.
* `/controller/unset-interlocker`: Unset an interlocker from use.


## Driver
Select and drive a train that is on a railway platform.

* `/driver/grab-train`: Grab a train.
  * Data parameters:
    * `train`, string: The train's name.
    * `engine`, string: The name of the train engine behaviour to use.
  * Return values:
    * `session-id`, integer: Number that identifies the server's current session.
    * `grab-id`, integer: Number that identifies the train driver.
* `/driver/release-train`: Release a grabbed train.
* `/driver/request-route`: Request a route for a grabbed train from a source to a destination signal.
* `/driver/request-route-id`: Request a specific route ID for a grabbed train.
* `/driver/direction`: Get a train's required physical driving direction for a given route.
* `/driver/drive-route`: Drive a grabbed train along its granted route in automatic or manual mode.
* `/driver/set-dcc-train-speed`: Set the DCC speed step of a grabbed train.
  * Data parameters:
    * `session-id`, integer: Number that identifies the server's current session.
    * `grab-id`, integer: Number that identifies the train driver.
    * `speed`, integer: The requested DCC speed step between `0` and `126`, inclusive.
    * `track-output`, string: The name of the digital railway control board to broadcast the requested DCC speed step.
  * No return value.
* `/driver/set-calibrated-train-speed`: Set the calibrated speed step of a grabbed train.
* `/driver/set-train-emergency-stop`: Perform an emergency stop for a grabbed train.
* `/driver/set-train-peripheral`: Set a peripheral of a grabbed train.


## Upload
Upload, process, and manage external files.

* `/upload/engine`: Upload a train engine.
* `/upload/refresh-engines`: Get a list of available train engines.
* `/upload/remove-engine`: Delete an uploaded train engine.
* `/upload/interlocker`: Upload an interlocker. 
  * Files parameters:
    * `file`: The BahnDSL (`*.bahn`) file to upload as file data.
  * Return values:
    * `status-code`, string: The status as a mnemonic.
    * `status-text`, string: Human readable description of the status code.
* `/upload/refresh-interlockers`: Get a list of available interlockers.
* `/upload/remove-interlocker`: Delete an uploaded interlocker.


## Monitor
Provide real-time state information of a railway platform.

* `/monitor/trains`: Get a list of trains.
    * Returns a multiline string. Each line contains information on one train each; in the format: `<train name> - grabbed: <yes|no>`
* `/monitor/train-state`: Get the state of a train.
* `/monitor/train-peripherals`: Get a list of peripherals of a train.
* `/monitor/track-outputs`: Get a list of track outputs.
* `/monitor/points`: Get a list of points.
* `/monitor/signals`: Get a list of signals.
* `/monitor/point-aspects`: Get the aspects of a point.
* `/monitor/signal-aspects`: Get the aspects of a signal.
* `/monitor/segments`: Get a list of segments.
* `/monitor/reversers`: Get a list of track loop reversers.
* `/monitor/peripherals`: Get a list of peripherals.
* `/monitor/verification-option`: Get whether plugins will be verified upon upload.
* `/monitor/verification-url`: Get the URL to the verification server.
* `/monitor/granted-routes`: Get a list of granted routes.
* `/monitor/route`: Get the details of a route.
* `/monitor/debug`: Get debugging information related to the dynamic containers.
* `/monitor/debug_extra`: Get extra debugging information related to the dynamic containers.
