# Jack audio adapter for Alesis Multimix8 USB 2.0

## Introduction

This simple program interfaces the [Alesis MultiMix8 USB 2.0 mixer](https://www.alesis.com/products/view/multimix-8-usb-2.0) to Jack.
Currently only supporting the 8 channel variant [there are 16 channel ones out there but I don't have one so can't test my code.]

This device is a decent budget mixer with digital effects and 8 channel recording. It has 24-bit 96kHz sampling for all 8 channels plus stereo mix bus and a stereo return for playback. It was made from ~2006 but is now EOL and unsupported. Alesis commissioned Ploytec GmbH to write the drivers for Windows and MacOS X. There has been one firmware update which needs a Win/Mac system to apply - this code only supports audio I/O.

I have used mine since around 2008 with Windows 7 and later Windows 10 DAW setups. It is now time to make it work under Linux as I am moving to 100% FOSS - in my case Ubuntu and Ardour.

## Jack settings
This code has been tested at 512 frames/period. The code supports 96kHz ONLY (why would you use less?) It should work at other jack frame settings but my PC cannot cope below 512 and the software will not support more than 1024 frames/period. We all use the lowest we can, right?

## Technical Details

My brother [@phlash](https://github.com/phlash) and I reverse engineered the weird protocol they used for the 10 channel input path (it uses USB BULK transfers of 128kB and bit slicing!) and the stereo output (ISO transfers, as per standard USB audio, with clock feedback.)

Since the MultiMix runs it's own clock, there is a need to sync the Jack audio streams with the USB interface. This is done using ring buffers and some buffer fill management to try and keep the latency stable. There is some additional latency which is unavoidable here; especially on the input side which only receives a USB BULK transfer once per 20ms (2048 frames!) Output sends USB ISO transfers at 5ms intervals (480 frames) but seems to need a queue of at least 3 transfers (adding 15ms) to remain stable under libusb. [If anyone can fix that, please do!] Given we expect the clock drift to be very small, the resampling 'technique' used to manage the buffers is nothing more than dropping or duplicating one frame per jack period. This is entirely adequate to keep up with the clock drift seen, and unobtrusive enough not to matter to me. There is further a 'dead band' of +/-48 frames (1ms) within which resampling is not applied in order to preserve the quality as best we can without overloading the PC. In pratice we measure the latency drifting slightly over time by around 2-3ms for a round trip through the mixer. You can hear this as mild 'phasing' if you dub an audio track through the device and back into your DAW, then play this alongside the original.

When working with a DAW, Jack can report the interface latency to allow the DAW to correct for any recording lag. This does indeed work with Ardour and this adapter code will estimate and report it's latency to other jack clients. You should get results within 2-3ms automatically without having to edit/slip the recorded track.

## Caveats

This software is NOT for the [FX series mixers](https://www.alesis.com/products/view/multimix-8-usb-fx) - they are class compliant stereo audio only, no adapters required.

The clock skew has really only been tested 'one way' since my PC clocks slightly slower than the mixer. I've not got another PC to try it on! Please report bugs here!
