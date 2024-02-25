# Jack audio adapter for Alesis Multimix8 USB 2.0

Welcome!

This simple program interfaces the [Alesis MultiMix8 USB 2.0 mixer](https://www.alesis.com/products/view/multimix-8-usb-2.0) to Jack.
Currently only supporting the 8 channel variant [there are 16 channel ones out there but I don't have one so can't test my code.]

This device is a decent budget mixer with digital effects and 8 channel recording. It has 24-bit 96kHz sampling for all 8 channels plus stereo mix bus and a stereo return for playback. It was made from ~2006 but is now EOL and unsupported. Alesis commissioned Ploytec GmbH to write the drivers for Windows and MacOS X. There has been one firmware update which needs a Win/Mac system to apply - this code only supports audio I/O.

I have used mine since around 2008 with Windows 7 and later Windows 10 DAW setups. It is now time to make it work under Linux as I am moving to 100% FOSS. My brother and I reverse engineered the weird protocol they used for the 10 channel input path (it uses USB BULK transfers!) and the stereo output (ISO transfers, as per standard USB audio.)

Since the device runs it's own clock, there is a need to sync the Jack audio streams with the USB interface. This is done using ring buffers and some buffer fill management to try and keep the latency stable. There is some additional latency which is unavoidable here; especially on the input side which only receives a BULK transfer once per 21ms. Output sends at 5ms intervals but seems to need a queue of min 3 transfers to remain stable under libusb. If anyone can fix that, please do!

NOTE: this is NOT for the [FX series mixers](https://www.alesis.com/products/view/multimix-8-usb-fx) - they are class compliant stereo audio only, no adapters required.
