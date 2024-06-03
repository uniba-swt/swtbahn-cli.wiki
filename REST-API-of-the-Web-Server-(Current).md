The organisation of the API is based on the functionalities needed by different user roles: administrator, controller, driver, uploader, and monitor. The API end points are defined in the `main` function of the [server.c](https://github.com/uniba-swt/swtbahn-cli/blob/master/server/src/server.c) file. Note that all APIs are called using [HTTP POST methods](https://www.w3schools.com/python/ref_requests_post.asp), whose parameters may include `data` and `files`. All APIs return an HTTP response, e.g., `OK` or `HTTP_BAD_REQUEST`.

# Administrator
Maintain overall control of a railway platform at all times.
## Startup
Start up the digital railway control boards and initialises the railway components (e.g., points, signals, trains) to defaults.
* HTTP-Method: POST
* Endpoint: /admin/startup
* Parameters: None
* Return values: None

## Shutdown
Release all grabbed trains and shuts down the digital railway control boards.
* HTTP-Method: POST
* Endpoint: /admin/shutdown
* Parameters: None
* Return values: None

## Setting the Track Output
Set the power state of all track outputs.
* HTTP-Method: POST
* Endpoint: /admin/set-track-output
* Parameters: 
  * `state`: integer: 0 - off, 1 - stop, 2 - soft_stop, 3 - go, state for the requested power state of all trackoutput
* Return values: None

## Setting the Verification Option
Set whether plugins will be verified upon upload.
* HTTP-Method: POST
* Endpoint: /admin/set-verification-option
* Parameters:
  * `verification-option`: boolean, true (enable) or false (disable)
* Return values: None

## Setting the Verification url
Set the URL of the verification server to use for verification on upload.
* HTTP-Method: POST
* Endpoint: /admin/set-verification-url
* Parameters:
  * `verification-url`: string with the verification server url
* Return values: None

## Releasing a train (forced)
Release a grabbed train.
* HTTP-Method: POST
* Endpoint: /admin/release-train
* Parameters:
  * `train`: string with the train's name
* Return values: None

## Setting the speed of a train
Set the DCC speed step of a train.
* HTTP-Method: POST
* Endpoint: /admin/set-dcc-train-speed
* Parameters:
  * `train`: string with the train's name
  * `speed`: integer with the requested DCC speed step between `0` and `126`, inclusive
  * `track-output`: string with the name of the digital railway control board to broadcast the requested DCC speed step.
* Return values: None

# Controller
Select and control the tracklayout (points and signals) of a railway platform,.
## Release a route
Release a route.
* HTTP-Method: POST
* Endpoint: /controller/release-route
* Parameters:
  * `route-id`: string with route-id
* Return values: None

## Set point
Set the aspect of a point.
* HTTP-Method: POST
* Endpoint: /controller/set-point
* Parameters:
  * `point`: string with point-id
  * `state`: string "normal" or "reverse"
* Return values: None

## Set a Signal
Set the aspect of a signal.
* HTTP-Method: POST
* Endpoint: /controller/set-signal
* Parameters:
  * `signal`: String with signal-id
  * `state`: String "aspect_go" or "aspect_stop" or "aspect_caution" or "aspect_shunt" (not every signal supports every state)
* Return value: None

## Set a peripheral
Set the aspect of a peripheral.
* HTTP-Method: POST
* Endpoint: /controller/set-peripheral
* Parameters:
  * `verification-url`: String with url to verification file
* Return values: None

## Get the Interlocker
Get the name of the interlocker in use.
* HTTP-Method: POST
* Endpoint: /controller/get-interlocker
* Parameters: None
* Return Value:
  * Single line string with the name of the interlocker

## Set Interlocker
Set an interlocker to use.
* HTTP-Method: POST
* Endpoint: /controller/set-interlocker
* Parameters:
  * `interlocker`: String with the name of the installed interlocker to use
* Return Values:
  * Single line string with the name of the interlocker

## Unset interlocker
Unset an interlocker from use.
* HTTP-Method: POST
* Endpoint: /controller/unset-interlocker
* Parameters: 
  * `interlocker`: String with the name of the interlocker#
* Return values: None

# Driver
Select and drive a train that is on a railway platform
## Grab a train
Grab a train for driving.
* HTTP-Method: POST
* Endpoint: /driver/grab-train
* Parameters:
  * `train`: String with the name of the train
  * `engine`: String with the name of the train engine
* Return values:
  * `session-id`: integer, number for identifing the servers current session
  * `grab-id`: integer, number that identifies the train driver

## Release Train
Release the train from the current session.
* HTTP-Method: POST
* Endpoint: /driver-release-train
* Parameters:
  * `session-id`: Integer with session number
  * `grab-id`: Integer with grab number
* Return values: None

## Request Route
Request a route for a grabbed train from a source to a destination signal.
* HTTP-Method: POST
* Endpoint: /driver/request-route
* Parameters:
  * `session-id`: Integer with session number
  * `grab-id`: Integer with grab number
  * `source`: 
  * `destination`: 
* Return values:
  * Single line integer with route-id

## Request Route Id
Request a specific route ID for a grabbed train.
* HTTP-Method: POST
* Endpoint: /driver/request-route-id
* Parameters:
  * `session-id`: Integer with session number
  * `grab-id`: Integer with grab number
  * `route-id`: Integer with route-id
* Return values:
  * Single line string with "granted"
  
## Get direction from a train
Get a trains required physical driving direction for a given route.
* HTTP-Method: POST
* Endpoint: /driver/direction
* Parameters:
  * `train`: Single line string with the name of the train
  * `route-id`: Integer with the ID of the route
* Return Values:
  * Single line String with "forwards" or "backwards" (The direction can be recognized by the labels of the doors, 1 for forwards, 2 for backwards)

## Drive Route
Drive a grabbed train along its granted route in automatic or manual mode.
* HTTP-Method: POST
* Endpoint: /driver/drive-route
* Parameters:
  * `session-id`: Integer with session number
  * `grab-id`: Integer with grab number
  * `route-id`: Integer with the route-id
  * `mode`: String with mode "automatic"
* Return values:
  * Single line String: "Route [Route-ID] driving completed" when train has been driven.

## Set speed
Set the DCC speed of a grabbed train.
* HTTP-Method: POST
* Endpoint: /driver/set-dcc-train-speed
* Parameters:
  * `session-id`: Integer with session number
  * `grab-id`: Integer with grab number
  * `speedd`: Integer with dcc speed between 0 and 126
  * `track-output`: String with the name of the digital railway control board
* Return values: None

## Calibrate Speed Step
Set the speed of a grabbed train to a in the configuration predefinied speed.
* HTTP-Method: POST
* Endpoint: /driver/set-calibrated-train-speed
* Parameters:
  * `session-id`: Integer with session number
  * `grab-id`: Integer with grab number 
  * `speed`: Integer with speed between 0 and 999
  * `track-output`: String with the name of the digital railway control board
* Return values: None


## Emergency Stop
Perform an emergency stop for a grabbed train.
* HTTP-Method: POST
* Endpoint: /driver/set-train-emergency-stop
* Parameters:
  * `session-id`: Integer with session number
  * `grab-id`: Integer with grab number 
  * `track-output`: String with the name of the digital railway control board
* Return values: None

## Set Train Peripheral [?]
Set a peripheral of a grabbed train.
* HTTP-Method: POST
* Endpoint: /driver/set-train-peripheral
* Parameters:
  * `session-id`: Integer with session number
  * `grab-id`: Integer with grab number
  * `peripheral`: String with the name of the peripheral
  * `state`: String with the state
  * `track-output`: String with the name of the digital railway control board
* Return values: None

# Upload
## Add an Engine
Upload a train engine.
* HTTP-Method: POST
* Endpoint: /upload/engine
* Parameters:
  * `file`: Enginefile
* Return values: None

## List Train engines
Get a list of available train engines.
* HTTP-Method: POST
* Endpoint: /upload/refresh-engines
* Parameters: None
* Return values:
  * Multiline String with names of engines (one per line)
   
## Remove an Engine
Delete an uploaded train engine.
* HTTP-Method: POST
* Endpoint: /upload/remove-engine
* Parameters:
  * `engine-name`: String with the name of the engine to remove
* Return values: None

## Add an Interlocker
Upload an interlocker.
* HTTP-Method: POST
* Endpoint: /upload/interlocker
* Parameters:
  * `file`: File of the Interlocker
* Return values: None


## List interlockers
Get a list of available interlockers.
* HTTP-Method: POST
* Endpoint: /upload/refresh-interlockers
* Parameters: None
* Return values:
  * Multiline String with list of interlocker names (one per line)

## Remove an interlocker
Delete an uploaded interlocker.
* HTTP-Method: POST
* Endpoint: /upload/remove-interlocker
* Parameters: 
  * `interlocker-name`: String with the name of the interlocker to remove
* Return values: None

# Monitor
Provide real-time state information of a railway platform.
## List Trains
Get a list of trains which are currently registered on the track.
* HTTP-Method: POST
* Endpoint: /monitor/trains
* Parameters: None
* Return values:
  * Multiline String with all trains (one per line)

## Get State of a train
Get the state of a train.
* HTTP-Method: POST
* Endpoint: /monitor/train-state
* Parameters:
  * `train`: String with train_id / trainname
* Return values: Single line string with parameters
  * `grabbed`: Boolean, train grabbed
  * `on segment`: String segment-id
  * `on block`: String block-id
  * `orientation`: String with orientation of the train ("left" or "right")
  * `speed step`: String with Speed step
  * `detected Speed`: Integer with DCC speed
  * `direction`: Integer with driving direction of the train ("forwards" or "backwards")

## List peripherals
Get a list of peripherals of a train.
* HTTP-Method: POST
* Endpoint: /monitor/train-peripherals
* Parameters:
  * `train`: String with trainname
* Return values: Multiline String 
  * Name of Peripheral and Status (String: "on" or "off")

## Get Trackoutputs
Get a list of travck outputs.
* HTTP-Method: POST
* Endpoint: /monitor/track-outputs
* Parameters: None
* Return values: Multilinestring
  * Id of Peripheral (String) and State of it (String: "on" or "off")

## Get points
Get a list of points.
* HTTP-Method: POST
* Endpoint: /monitor/points
* Parameters: None
* Return values: Multilinestring
  * Point-Id : String, with id of point
  * State: String ("unknown", "normal", "reverse", "target state reached" or "target state not reached")

## Get signals
Get a list of signals.
* HTTP-Method: POST
* Endpoint: /monitor/signals
* Parameters: None
* Return values: Multilinestring
  * Signal-Id: String, with id of signal
  * State: String ("unknown", "normal" or "reverse")

## Get point aspect
Get the aspect of a point.
* HTTP-Method: POST
* Endpoint: /monitor/point-aspect
* Parameters:
  * `point`: String with id of the point
* Return values:
  * Point aspect, can be following values:
    * `normal`
    * `reverse`

## Get signal aspect
Get the aspect of a signal.
* HTTP-Method: POST
* Endpoint: /monitor/signal-aspects
* Parameters: 
  * `signal`: String with signal id
* Return values:
  * Signal aspect string, can be following values:
    * `aspect_go`
    * `aspect_stop`
    * `aspect_caution`
    * `aspect_shunt`

## Get segments
Get a list of segments.
* HTTP-Method: POST
* Endpoint: /monitor/segments
* Parameters: None
* Return values: Multilinestring
  * Segment Id: String with id of Segment
  * occupied: String is segment occupied (train-id or "unknown" when its occupied, "no" when it isn`t")

## Get reversers
Get a list of track loop reversers.
* HTTP-Method: POST
* Endpoint: /monitor/reversers
* Parameters: None
* Return values: Multilinestring
  * Reverser-Id: String with Reverser ID
  * State: String("unknown", "on" or "off)

## Get peripherals
Get a list of peripherals.
* HTTP-Method: POST
* Endpoint: /monitor/peripherals
* Parameters: None
* Return values: Multilinestring
  * Peripheral ID: String
  * State ID: String
  * State: String

## Get verification option
Get whether plugins will be verified upon upload.
* HTTP-Method: GET
* Endpoint: /monitor/verification-option
* Parameters: None
* Return values:
  * `verification-enabled`: Boolean

## Get verification url
Get the URL to the verification server.
* HTTP-Method: POST
* Endpoint: /monitor/verification-url
* Parameters: None
* Return values:
  * `verification-url`: String with URL

## Get granted routes
Get a list of granted routes along the trains which requested them on the current track.
* HTTP-Method: POST
* Endpoint: /monitor/granted-routes
* Parameters: None
* Return values: Multiline String
  * `route id`: String
  * `train`: String

## Get route
Get the details of a route.
* HTTP-Method: POST
* Endpoint: /monitor/route
* Parameters: 
  * `route-id`: String with id of the route
* Return values:
  * `route id`: String with route id
  * `source signal`: String
  * `destination signal`: String
  * `orientation`: String ("clockwise" or "anticlockwise")
  * `length`: Number (in cm XX.YY)
  * `path`: List of Segments
  * `sections`: List of sections
  * `points`: List of points
  * `confliction route ids`: List of routes
  * `status`: None
  * `granted confliction route ids`: String ("none" or list of numbers (route ids))
  * `route clear`: String ("yes", "no")
  * `granted train`: String ("none" or train id)
