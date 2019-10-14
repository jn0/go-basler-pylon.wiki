This is where we are now:
```
attachDevice():ok
Camera [2448×2048] [2676:ba02:2:6:2] [Basler] [acA2440-35um]
openCamera():ok
configureCamera: Gain.Set: Node is not writable.; cam is open
configureCamera():configureCamera: Gain.Set: Node is not writable.; cam is open
startCapture():ok
retrieveAndSave: No grab result data is referenced. Cannot access NULL pointer.
retrieveAndSave(1, 5000, /tmp/go-basler-pylon-test/):retrieveAndSave: No grab result data is referenced. Cannot access NULL pointer.
closeCamera():ok
--- FAIL: TestStart (0.43s)
	capture_test.go:24: camera is 2448×2048 (acA2440-35um by Basler) [2676:ba02:2:6:2]
	capture_test.go:33: `�$
Camera [2448×2048] [2676:ba02:2:6:2] [Basler] [acA2440-35um]
openCamera():ok
setHardwareTriggerConfiguration():ok
configureCamera: Gain.Set: Node is not writable.; cam is open
configureCamera():configureCamera: Gain.Set: Node is not writable.; cam is open
startCapture():ok
retrieveAndSave: There is already a thread waiting for a result.
retrieveAndSave(1, 1000, /tmp/go-basler-pylon-test/):retrieveAndSave: There is already a thread waiting for a result.
stopCapture():ok
FAIL
exit status 1
FAIL	_/home/jno/src/go-basler-pylon/pylon	0.481s
```
