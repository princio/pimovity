# pimovity

Object recognition for Mixed Reality: a HoloLens sends a photo to a Raspberry Pi, a
neural network on a USB stick finds the objects, and the HoloLens draws a box around them
in the 3D space of the room.

I wrote it in 2019 as a research engineer at Università Politecnica delle Marche. The
system is described in:

> B. Naticchia, A. Corneli, A. Carbonari, F. Bosché, L. Principi, *Augmented
> Reality Application Supporting On-Site Secondary Building Assets Management*,
> Creative Construction Conference 2019. https://doi.org/10.3311/CCC2019-110

## The problem

Surveying the small assets of a building, such as fire extinguishers, is slow and
costly. The idea is to recognise them on the spot, by looking at them. The operator walks
around, so everything must be portable and the network must run on site.

```
 HoloLens (C#, Unity)                          Server (C++, Raspberry Pi or PC)
┌────────────────────────────┐               ┌──────────────────────────┐
│ 1. tap: take a photo, save │  raw pixels   │ 2. Intel Movidius stick: │
│    the point looked at     │ ────────────► │    tiny YOLOv2           │
│                            │   416x234     │          ▼               │
│ 3. draw the box in the 3D  │ ◄──────────── │    decode, filter the    │
│    space of the room       │     boxes     │    boxes                 │
│                            │               │                          │
│ 4. between taps: stream    │     JPEG      │ 5. show it on a screen,  │
│    the mixed reality view  │ ────────────► │    for the demo          │
└────────────────────────────┘   896x504     └──────────────────────────┘
```

The code is on two branches:

- [`holooj2-rasp`](../../tree/holooj2-rasp): portable, the server runs on the Raspberry Pi;
- [`holooj2`](../../tree/holooj2): the server runs on a Linux PC and also shows the mixed
  reality view (steps 4 and 5).

`master` has the setup for [testing without the HoloLens](#testing-without-the-hololens).

## Engineering choices

**Raw pixels instead of JPEG.** I measured both, 150 photos per test (paper, Table 1):

| Image | JPEG: encode + send | Raw: send |
|---|---|---|
| 1408x792 | 94 + 5 ms | 111 ms |
| 896x504 | 46 + 2 ms | 45 ms |
| 416x234 | 36 + 0.8 ms | **10 ms** |

The network input is 416 pixels wide, and at that size compressing costs more than it
saves. So the HoloLens scales the frame (10 ms at most, not in the table) and sends it raw.

**One connection, two uses.** While connected, the HoloLens streams its mixed reality view,
the room with the holograms on it, so that the demo can be followed on a screen. A tap
interrupts the stream: the next frame goes to the network as a raw photo, and the stream
resumes after the answer. I wrote a small protocol over TCP for both: each packet says its
length and type. UDP was only a test: the Wi-Fi varied more than the protocol.

**From a 2D box to the 3D space.** The network finds a rectangle in a photo, but the box has
to stay in the room, around the object. The HoloLens creates it as a 3D object at the point
the user was looking at, upright and facing the user, and scales it with the distance. The
point is saved with the photo, because the user can move before the answer arrives.

**No queue.** Frames that arrive during processing are skipped, so the delay does not
grow.

**YOLO decoding ported.** The stick returns the raw output of the network. I
ported the last layer of darknet, which turns it into boxes, to a different memory
layout. Sizes, anchors and classes come from a `.meta` file: the same program runs the 80
COCO classes or a network trained on fire extinguishers.

**A bug worth remembering.** The HoloLens converted the frame to RGB, but a BMP stores
BGR: the network saw red extinguishers as blue. Fixing it improved the detection a lot.

## How it evolved

March 2019: a HoloLens application for the measurements. April–May: a
[server in C](https://github.com/princio/holooj-raspberry). June–July: the server in C++,
first on a PC, then on the Raspberry Pi. I gave a live demo at the CCC Summer School 2019.

## Build

On `holooj2-rasp`, `install.sh` installs the dependencies and builds the program:

```sh
./install.sh
cd release
./gengi --iface wlan0 --port 8000 --ale fe   # fe: fire extinguishers
```

The script dates from 2019. Read it before running it:

- it uses `sudo`, and also installs TensorFlow and darkflow with `sudo pip3`, which are
  needed to convert a network but not to run the server;
- `libjpeg-turbo8-dev` is an Ubuntu package: on Raspberry Pi OS replace it with
  `libjpeg62-turbo-dev`;
- it does not install `libturbojpeg0-dev`, which the build needs.

The Unity steps are in the [README of that branch](../../blob/holooj2-rasp/README.md).
`master` also needs OpenCV 4 and your own paths in `CMakeLists.txt`.

### Testing without the HoloLens

To test the server without the headset I used a Raspberry Pi camera: it is the code on
`master`. `data/python/cam_bridge.py` sends the video to the server on a PC, which corrects
the lens distortion, looks for people, and sends video and boxes to Unity. Video and network
run in two threads, so a slow inference does not stop the video.

## Known limitations

- It is a research prototype: the paper reports first feasibility tests.
- It depends on hardware and an SDK that are no longer maintained.
- The HoloLens draws only the most probable object. The box is centred on the gaze point,
  not on the detected position, and its size is approximate.
- Some addresses and paths are written in the code, and `raspi.py` does not run.

## Credits

[darknet](https://github.com/pjreddie/darknet) for the decoding; an Intel example for the
code that drives the stick (authors in `src/ncs.cpp`).

## License

[MIT](LICENSE), for my code on all the branches. Third-party code and packages keep their
own licenses.

## Use of AI

In December 2026 I used Claude, an AI assistant by Anthropic, to write this README from
the code, its history and the paper. The code is the original one from 2019.
