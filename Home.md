This is where we are now:
```
attachDevice():ok
Camera [2448×2048]
	fullName=[2676:ba02:2:6:2]
	vendorName=[Basler]
	modelName=[acA2440-35um]
	serialNumber=[22740358]
	deviceVersion=[<no DeviceVersion>]
	productId=[0xba02]
	vendorId=[0x2676]
openCamera():ok
configureCamera():ok
Taken image 2448x2048
Gray value of first pixel: 0

callback(w=2448, h=2048, pxt=17301505, size=5013504, buf=0x0)
FrameCallback(w=2448, h=2048, pt=01080001=<EPixelType:MONO(8)0001>, size=5013504, buffer=0x0...)
Callback returned 0

Taken image 2448x2048
Gray value of first pixel: 0

callback(w=2448, h=2048, pxt=17301505, size=5013504, buf=0x0)
FrameCallback(w=2448, h=2048, pt=01080001=<EPixelType:MONO(8)0001>, size=5013504, buffer=0x0...)
Callback returned 0

Taken image 2448x2048
Gray value of first pixel: 0

callback(w=2448, h=2048, pxt=17301505, size=5013504, buf=0x0)
FrameCallback(w=2448, h=2048, pt=01080001=<EPixelType:MONO(8)0001>, size=5013504, buffer=0x0...)
Callback returned 0

Taken image 2448x2048
Gray value of first pixel: 0

callback(w=2448, h=2048, pxt=17301505, size=5013504, buf=0x0)
FrameCallback(w=2448, h=2048, pt=01080001=<EPixelType:MONO(8)0001>, size=5013504, buffer=0x0...)
Callback returned 0

Taken image 2448x2048
Gray value of first pixel: 2

callback(w=2448, h=2048, pxt=17301505, size=5013504, buf=0x2)
FrameCallback(w=2448, h=2048, pt=01080001=<EPixelType:MONO(8)0001>, size=5013504, buffer=0x2...)
Callback returned 0

Taken image 2448x2048
Gray value of first pixel: 2

callback(w=2448, h=2048, pxt=17301505, size=5013504, buf=0x2)
FrameCallback(w=2448, h=2048, pt=01080001=<EPixelType:MONO(8)0001>, size=5013504, buffer=0x2...)
Callback returned 0

Taken image 2448x2048
Gray value of first pixel: 0

callback(w=2448, h=2048, pxt=17301505, size=5013504, buf=0x0)
FrameCallback(w=2448, h=2048, pt=01080001=<EPixelType:MONO(8)0001>, size=5013504, buffer=0x0...)
Callback returned 0

Taken image 2448x2048
Gray value of first pixel: 0

callback(w=2448, h=2048, pxt=17301505, size=5013504, buf=0x0)
FrameCallback(w=2448, h=2048, pt=01080001=<EPixelType:MONO(8)0001>, size=5013504, buffer=0x0...)
Callback returned 0

Taken image 2448x2048
Gray value of first pixel: 0

callback(w=2448, h=2048, pxt=17301505, size=5013504, buf=0x0)
FrameCallback(w=2448, h=2048, pt=01080001=<EPixelType:MONO(8)0001>, size=5013504, buffer=0x0...)
Callback returned 0

Taken image 2448x2048
Gray value of first pixel: 0

callback(w=2448, h=2048, pxt=17301505, size=5013504, buf=0x0)
FrameCallback(w=2448, h=2048, pt=01080001=<EPixelType:MONO(8)0001>, size=5013504, buffer=0x0...)
Callback returned 0

fetch(idx):ok
CloseCamera() called
closeCamera():ok
--- FAIL: TestStart (5.45s)
	capture_test.go:31: camera USB[2676:ba02] is 2448×2048 "acA2440-35um" by "Basler", "2676:ba02:2:6:2", serial "22740358", version "<no DeviceVersion>"
	capture_test.go:50: cb: (pylon.FrameCallbackType)(0x5a2850)
	capture_test.go:60: No scans taken.
FAIL
exit status 1
FAIL	_/home/jno/src/go-basler-pylon/pylon	5.456s
```
