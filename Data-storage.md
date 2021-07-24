Mobile Badger saves all exfiltrated data:
- on internal memory card (in some places it is called "fallback storage")
- on attached USB external drive ("target drive")

### How connected drives are discovered

When an USB Mass Storage device is connected to (or disconnected from) a Linux computer, series of udev events are generated. Particularly there is "add" event for each detected device, and each detected partition. Such events can be intercepted and can eg. run some program, create and start a new systemd service etc.

Mobile Badger works by intercepting such rules and creating ephemeral systemd services (living until the device is still connected). Each partition is:
- recognized
- checked for [encryption](https://github.com/drivebadger/drivebadger/wiki/Encryption-support) - using the same mechanisms and keys, that are used by Drive Badger
- decrypted (if the key is available)
- mounted
- processed by the same [hooks](https://github.com/drivebadger/drivebadger/wiki/Hook-repositories), that are used by Drive Badger
- exfiltrated - again, using the same [exclusion rules](https://github.com/drivebadger/drivebadger/wiki/Configuration-repositories), that are used by Drive Badger
- closed


### Fallback storage





compat with Drive Badger persistent partition drives
