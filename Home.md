## Release Notes

### Added

* Added Alexa voice control for compatible Yamaha network receivers through Sinric Pro.
* Added support for:

  * Power on/off
  * Volume up/down
  * Absolute volume control
  * Mute/unmute
  * Play, pause, stop, next, and previous
  * Input/source selection
  * Yamaha zone selection
* Added automatic conversion between Alexa's percentage-based volume and the Yamaha receiver's native volume scale.
* Added cross-platform support for Windows, macOS, and Linux.
* Added example configuration file and installation documentation.
* Added optional Windows service installation scripts.

### Fixed

* Fixed Sinric Pro 5.1.0 volume adjustment compatibility with Alexa.
* Corrected handling of Alexa relative volume commands, which send the adjustment value through `requestValue.volume`.
* Restored support for absolute `setVolume` commands.
* Added a `patch-package` patch so the Sinric Pro volume fix is automatically applied after installation.

### Documentation

* Added comprehensive setup instructions for Sinric Pro and Alexa.
* Added Yamaha receiver compatibility guidance and YXC API testing instructions.
* Added troubleshooting, configuration, security, and usage documentation.
* Added instructions for running the bridge as a Windows service.

### Technical

* Pinned Sinric Pro to version 5.1.0 to ensure compatibility with the included patch.
* Added `patch-package` and an automatic `postinstall` script.
* Added `.gitignore` protection for `config.json`, `node_modules`, and local system files.
* Included `package-lock.json` for reproducible dependency installation.
