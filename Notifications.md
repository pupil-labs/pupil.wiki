`v0.8` of the Pupil software introduces a consistent naming scheme for message topics. They are used to publish and subscribe to the [`IPC Backbone`](https://github.com/pupil-labs/pupil/wiki/Pupil-Interprocess-and-Network-Communication). Pre-defined message topics are `pupil`, `gaze`, `notify`, `delayed_notify`, `logging`. Notifications sent with the `notify_all()` function of the `Plugin` class will be published automatically as `notify.<notification subject>`.

## Message Reactor and Emitter Documentation
From version `v0.8` on, every actor who either reacts to or emits messages is supposed to document its behaviour. Therefore every actor should react to `notify.notification.should_doc` by emitting a message with the topic `notify.notification.doc`. The answer's payload should be a serialized dictionary with the following format:
```
{
  'subject':'notification.doc',
  'actor': <actor name>,
  'doc': <string containing documentation>
}
```

Plugins use notifications as primary communication channel to the IPC Backbone. This makes plugins natural actors in the Pupil message scheme. To simplify the above mentioned documentation behaviour, plugins will only have to add an [docstring](https://www.python.org/dev/peps/pep-0257/) to their `on_notify()` method. It should include an list of messages to which the plugin reacts and those which the plugin emits itself. The docstring should follow [Google docstring style](http://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_google.html). The main process will automatically generate messages in the format from above using the plugin's class name as `actor` and the `on_notify()` docstring as content for the `doc` key.

## Notification Overview

### Built-in Plugin


**Eye Process**

Reacts to notifications | Emits notifications
--- | ---
`set_detection_mapping_mode`: Sets detection method | `eye_process.started`: Eye process started
`eye_process.should_stop`: Stops the eye process | `eye_process.stopped`: Eye process stopped
`recording.started`: Starts recording eye video | `pupil.<eye id>`: Pupil data
`recording.stopped`: Stops recording eye video |



**Main Process**

Reacts to notifications: | Emits notifications
--- | ---
`launcher_process.should_stop`: Stops the launcher process |
`eye_process.should_start`: Starts the eye process |



**Service Process (Pupil Service)**

Reacts to notifications: | Emits notifications
--- | ---
`set_detection_mapping_mode`: Sets detection method | `eye_process.should_start`
`start_plugin`: Starts given plugin with the given arguments | `eye_process.should_stop`
`eye_process.started`: Sets the detection method eye process | `set_detection_mapping_mode`
`service_process.should_stop`: Stops the service process | `service_process.started`
|| `service_process.stopped`
|| `launcher_process.should_stop`



**World Process (Pupil Capture)**

Reacts to notifications: | Emits notifications
--- | ---
`set_detection_mapping_mode` | `eye_process.should_start`
`start_plugin` | `eye_process.should_stop`
`eye_process.started` | `set_detection_mapping_mode`
|| `world_process.started`
|| `world_process.stopped`
|| `recording.should_stop`: Emits on camera failure
|| `launcher_process.should_stop`



**Recorder**

Reacts to notifications: | Emits notifications
--- | ---
`recording.should_start`: Starts a new recording session | `recording.started`: New recording session started
`recording.should_stop`: Stops current recording session | `recording.stopped`: Current recording session stopped



**Calibration Plugin**

Reacts to notifications: | Emits notifications
--- | ---
`calibration.should_start`: Starts the calibration procedure | `calibration.started`: Calibration procedure started
`calibration.should_stop`: Stops the calibration procedure | `calibration.stopped`: Calibration procedure stopped

Additionally the `HMD Calibration` plugin reacts to `calibration.add_ref_data`.



**Pupil Remote**

Reacts to notifications: | Emits notifications
--- | ---
|| `recording.should_start`
|| `recording.should_stop`
|| `calibration.should_start`
|| `calibration.should_stop`
As part of the remote functionality, every notification received over the network will be pushed to the `IPC Backbone`.


### Community Plugins
This is the place to document message behaviour for community plugins. Feel free to add your own documentation. Follow the style from aboves built-in plugin overview.