# Hi there 👋

I build tools for capturing the real world in 3D and 4D.
Right now I'm working on **[splatIV](https://capture.wascape.com)**: turn a few phones into a synced camera rig and capture moving scenes as **4D Gaussian splats**.

<p align="center"><img src="banner.svg" width="100%" alt="Phones orbiting a 4D Gaussian splat"></p>

## 🎥 splatIV: multi-phone 4D capture

- **Any phones, one rig:** Android and iPhone/iPad join the same rig by QR code or find each other on Wi-Fi by themselves
- **Frame-level sync:** shared network clock plus software genlock, so every camera's frames land on the same beat
- **Pro camera controls:** manual ISO, shutter, focus and white balance; 4K HEVC, 10-bit HLG, RAW (DNG) photo series
- **AR room setup:** ARCore / ARKit (with LiDAR) measures the room and shows each camera where to stand
- **Matched cameras:** every phone is matched to a sheet of white paper, so different makes look alike
- **Ready for reconstruction:** camera positions, lens data, gyroscope logs and per-frame timestamps saved with every take
- **Cloud building:** accounts, subscriptions and pay-per-scene reconstruction

## 🧰 What I work with

**Mobile:** React Native · Expo · Kotlin (Camera2, ARCore) · Swift (AVFoundation, ARKit, Core Motion)
**Web & backend:** TypeScript · JavaScript · Python · Cloudflare Pages / Workers / D1
**3D & vision:** Gaussian splatting · camera calibration · video sync · compression

## 🔭 Currently

- Testing mixed iPhone and Android rigs
- Building in-app purchases for iOS
- Working on 4DGS compression and a lightweight web player

## 🧊 The rig in 3D

Eight phones on stands around a subject, two rings high: the layout splatIV plans and measures in the room. Drag to turn it.

```stl
solid rig
facet normal -1.000 0.000 0.000
outer loop
vertex -0.180 -0.120 0.000
vertex -0.180 -0.120 0.900
vertex -0.180 0.120 0.900
endloop
endfacet
facet normal -1.000 0.000 0.000
outer loop
vertex -0.180 -0.120 0.000
vertex -0.180 0.120 0.900
vertex -0.180 0.120 0.000
endloop
endfacet
facet normal 1.000 0.000 0.000
outer loop
vertex 0.180 -0.120 0.000
vertex 0.180 0.120 0.000
vertex 0.180 0.120 0.900
endloop
endfacet
facet normal 1.000 0.000 0.000
outer loop
vertex 0.180 -0.120 0.000
vertex 0.180 0.120 0.900
vertex 0.180 -0.120 0.900
endloop
endfacet
facet normal 0.000 -1.000 0.000
outer loop
vertex -0.180 -0.120 0.000
vertex 0.180 -0.120 0.000
vertex 0.180 -0.120 0.900
endloop
endfacet
facet normal 0.000 -1.000 0.000
outer loop
vertex -0.180 -0.120 0.000
vertex 0.180 -0.120 0.900
vertex -0.180 -0.120 0.900
endloop
endfacet
facet normal 0.000 1.000 0.000
outer loop
vertex -0.180 0.120 0.000
vertex -0.180 0.120 0.900
vertex 0.180 0.120 0.900
endloop
endfacet
facet normal 0.000 1.000 0.000
outer loop
vertex -0.180 0.120 0.000
vertex 0.180 0.120 0.900
vertex 0.180 0.120 0.000
endloop
endfacet
facet normal 0.000 0.000 -1.000
outer loop
vertex -0.180 -0.120 0.000
vertex -0.180 0.120 0.000
vertex 0.180 0.120 0.000
endloop
endfacet
facet normal 0.000 0.000 -1.000
outer loop
vertex -0.180 -0.120 0.000
vertex 0.180 0.120 0.000
vertex 0.180 -0.120 0.000
endloop
endfacet
facet normal 0.000 0.000 1.000
outer loop
vertex -0.180 -0.120 0.900
vertex 0.180 -0.120 0.900
vertex 0.180 0.120 0.900
endloop
endfacet
facet normal 0.000 0.000 1.000
outer loop
vertex -0.180 -0.120 0.900
vertex 0.180 0.120 0.900
vertex -0.180 0.120 0.900
endloop
endfacet
facet normal -1.000 0.000 0.000
outer loop
vertex -0.250 -0.140 0.900
vertex -0.250 -0.140 1.450
vertex -0.250 0.140 1.450
endloop
endfacet
facet normal -1.000 0.000 0.000
outer loop
vertex -0.250 -0.140 0.900
vertex -0.250 0.140 1.450
vertex -0.250 0.140 0.900
endloop
endfacet
facet normal 1.000 0.000 0.000
outer loop
vertex 0.250 -0.140 0.900
vertex 0.250 0.140 0.900
vertex 0.250 0.140 1.450
endloop
endfacet
facet normal 1.000 0.000 0.000
outer loop
vertex 0.250 -0.140 0.900
vertex 0.250 0.140 1.450
vertex 0.250 -0.140 1.450
endloop
endfacet
facet normal 0.000 -1.000 0.000
outer loop
vertex -0.250 -0.140 0.900
vertex 0.250 -0.140 0.900
vertex 0.250 -0.140 1.450
endloop
endfacet
facet normal 0.000 -1.000 0.000
outer loop
vertex -0.250 -0.140 0.900
vertex 0.250 -0.140 1.450
vertex -0.250 -0.140 1.450
endloop
endfacet
facet normal 0.000 1.000 0.000
outer loop
vertex -0.250 0.140 0.900
vertex -0.250 0.140 1.450
vertex 0.250 0.140 1.450
endloop
endfacet
facet normal 0.000 1.000 0.000
outer loop
vertex -0.250 0.140 0.900
vertex 0.250 0.140 1.450
vertex 0.250 0.140 0.900
endloop
endfacet
facet normal 0.000 0.000 -1.000
outer loop
vertex -0.250 -0.140 0.900
vertex -0.250 0.140 0.900
vertex 0.250 0.140 0.900
endloop
endfacet
facet normal 0.000 0.000 -1.000
outer loop
vertex -0.250 -0.140 0.900
vertex 0.250 0.140 0.900
vertex 0.250 -0.140 0.900
endloop
endfacet
facet normal 0.000 0.000 1.000
outer loop
vertex -0.250 -0.140 1.450
vertex 0.250 -0.140 1.450
vertex 0.250 0.140 1.450
endloop
endfacet
facet normal 0.000 0.000 1.000
outer loop
vertex -0.250 -0.140 1.450
vertex 0.250 0.140 1.450
vertex -0.250 0.140 1.450
endloop
endfacet
facet normal -1.000 0.000 0.000
outer loop
vertex -0.110 -0.110 1.470
vertex -0.110 -0.110 1.720
vertex -0.110 0.110 1.720
endloop
endfacet
facet normal -1.000 0.000 0.000
outer loop
vertex -0.110 -0.110 1.470
vertex -0.110 0.110 1.720
vertex -0.110 0.110 1.470
endloop
endfacet
facet normal 1.000 0.000 0.000
outer loop
vertex 0.110 -0.110 1.470
vertex 0.110 0.110 1.470
vertex 0.110 0.110 1.720
endloop
endfacet
facet normal 1.000 0.000 0.000
outer loop
vertex 0.110 -0.110 1.470
vertex 0.110 0.110 1.720
vertex 0.110 -0.110 1.720
endloop
endfacet
facet normal 0.000 -1.000 0.000
outer loop
vertex -0.110 -0.110 1.470
vertex 0.110 -0.110 1.470
vertex 0.110 -0.110 1.720
endloop
endfacet
facet normal 0.000 -1.000 0.000
outer loop
vertex -0.110 -0.110 1.470
vertex 0.110 -0.110 1.720
vertex -0.110 -0.110 1.720
endloop
endfacet
facet normal 0.000 1.000 0.000
outer loop
vertex -0.110 0.110 1.470
vertex -0.110 0.110 1.720
vertex 0.110 0.110 1.720
endloop
endfacet
facet normal 0.000 1.000 0.000
outer loop
vertex -0.110 0.110 1.470
vertex 0.110 0.110 1.720
vertex 0.110 0.110 1.470
endloop
endfacet
facet normal 0.000 0.000 -1.000
outer loop
vertex -0.110 -0.110 1.470
vertex -0.110 0.110 1.470
vertex 0.110 0.110 1.470
endloop
endfacet
facet normal 0.000 0.000 -1.000
outer loop
vertex -0.110 -0.110 1.470
vertex 0.110 0.110 1.470
vertex 0.110 -0.110 1.470
endloop
endfacet
facet normal 0.000 0.000 1.000
outer loop
vertex -0.110 -0.110 1.720
vertex 0.110 -0.110 1.720
vertex 0.110 0.110 1.720
endloop
endfacet
facet normal 0.000 0.000 1.000
outer loop
vertex -0.110 -0.110 1.720
vertex 0.110 0.110 1.720
vertex -0.110 0.110 1.720
endloop
endfacet
facet normal -1.000 0.000 0.000
outer loop
vertex -0.300 -0.300 -0.020
vertex -0.300 -0.300 0.000
vertex -0.300 0.300 0.000
endloop
endfacet
facet normal -1.000 0.000 0.000
outer loop
vertex -0.300 -0.300 -0.020
vertex -0.300 0.300 0.000
vertex -0.300 0.300 -0.020
endloop
endfacet
facet normal 1.000 0.000 0.000
outer loop
vertex 0.300 -0.300 -0.020
vertex 0.300 0.300 -0.020
vertex 0.300 0.300 0.000
endloop
endfacet
facet normal 1.000 0.000 0.000
outer loop
vertex 0.300 -0.300 -0.020
vertex 0.300 0.300 0.000
vertex 0.300 -0.300 0.000
endloop
endfacet
facet normal 0.000 -1.000 0.000
outer loop
vertex -0.300 -0.300 -0.020
vertex 0.300 -0.300 -0.020
vertex 0.300 -0.300 0.000
endloop
endfacet
facet normal 0.000 -1.000 0.000
outer loop
vertex -0.300 -0.300 -0.020
vertex 0.300 -0.300 0.000
vertex -0.300 -0.300 0.000
endloop
endfacet
facet normal 0.000 1.000 0.000
outer loop
vertex -0.300 0.300 -0.020
vertex -0.300 0.300 0.000
vertex 0.300 0.300 0.000
endloop
endfacet
facet normal 0.000 1.000 0.000
outer loop
vertex -0.300 0.300 -0.020
vertex 0.300 0.300 0.000
vertex 0.300 0.300 -0.020
endloop
endfacet
facet normal 0.000 0.000 -1.000
outer loop
vertex -0.300 -0.300 -0.020
vertex -0.300 0.300 -0.020
vertex 0.300 0.300 -0.020
endloop
endfacet
facet normal 0.000 0.000 -1.000
outer loop
vertex -0.300 -0.300 -0.020
vertex 0.300 0.300 -0.020
vertex 0.300 -0.300 -0.020
endloop
endfacet
facet normal 0.000 0.000 1.000
outer loop
vertex -0.300 -0.300 0.000
vertex 0.300 -0.300 0.000
vertex 0.300 0.300 0.000
endloop
endfacet
facet normal 0.000 0.000 1.000
outer loop
vertex -0.300 -0.300 0.000
vertex 0.300 0.300 0.000
vertex -0.300 0.300 0.000
endloop
endfacet
facet normal 1.000 0.000 -0.000
outer loop
vertex 2.220 0.020 0.000
vertex 2.220 0.020 1.300
vertex 2.220 -0.020 1.300
endloop
endfacet
facet normal 1.000 0.000 0.000
outer loop
vertex 2.220 0.020 0.000
vertex 2.220 -0.020 1.300
vertex 2.220 -0.020 0.000
endloop
endfacet
facet normal -1.000 0.000 0.000
outer loop
vertex 2.180 0.020 0.000
vertex 2.180 -0.020 0.000
vertex 2.180 -0.020 1.300
endloop
endfacet
facet normal -1.000 0.000 0.000
outer loop
vertex 2.180 0.020 0.000
vertex 2.180 -0.020 1.300
vertex 2.180 0.020 1.300
endloop
endfacet
facet normal 0.000 1.000 0.000
outer loop
vertex 2.220 0.020 0.000
vertex 2.180 0.020 0.000
vertex 2.180 0.020 1.300
endloop
endfacet
facet normal 0.000 1.000 -0.000
outer loop
vertex 2.220 0.020 0.000
vertex 2.180 0.020 1.300
vertex 2.220 0.020 1.300
endloop
endfacet
facet normal -0.000 -1.000 0.000
outer loop
vertex 2.220 -0.020 0.000
vertex 2.220 -0.020 1.300
vertex 2.180 -0.020 1.300
endloop
endfacet
facet normal -0.000 -1.000 0.000
outer loop
vertex 2.220 -0.020 0.000
vertex 2.180 -0.020 1.300
vertex 2.180 -0.020 0.000
endloop
endfacet
facet normal 0.000 -0.000 -1.000
outer loop
vertex 2.220 0.020 0.000
vertex 2.220 -0.020 0.000
vertex 2.180 -0.020 0.000
endloop
endfacet
facet normal -0.000 0.000 -1.000
outer loop
vertex 2.220 0.020 0.000
vertex 2.180 -0.020 0.000
vertex 2.180 0.020 0.000
endloop
endfacet
facet normal 0.000 0.000 1.000
outer loop
vertex 2.220 0.020 1.300
vertex 2.180 0.020 1.300
vertex 2.180 -0.020 1.300
endloop
endfacet
facet normal 0.000 0.000 1.000
outer loop
vertex 2.220 0.020 1.300
vertex 2.180 -0.020 1.300
vertex 2.220 -0.020 1.300
endloop
endfacet
facet normal 1.000 0.000 -0.000
outer loop
vertex 2.250 0.100 1.300
vertex 2.250 0.100 1.480
vertex 2.250 -0.100 1.480
endloop
endfacet
facet normal 1.000 0.000 0.000
outer loop
vertex 2.250 0.100 1.300
vertex 2.250 -0.100 1.480
vertex 2.250 -0.100 1.300
endloop
endfacet
facet normal -1.000 0.000 0.000
outer loop
vertex 2.170 0.100 1.300
vertex 2.170 -0.100 1.300
vertex 2.170 -0.100 1.480
endloop
endfacet
facet normal -1.000 0.000 0.000
outer loop
vertex 2.170 0.100 1.300
vertex 2.170 -0.100 1.480
vertex 2.170 0.100 1.480
endloop
endfacet
facet normal 0.000 1.000 0.000
outer loop
vertex 2.250 0.100 1.300
vertex 2.170 0.100 1.300
vertex 2.170 0.100 1.480
endloop
endfacet
facet normal 0.000 1.000 -0.000
outer loop
vertex 2.250 0.100 1.300
vertex 2.170 0.100 1.480
vertex 2.250 0.100 1.480
endloop
endfacet
facet normal 0.000 -1.000 0.000
outer loop
vertex 2.250 -0.100 1.300
vertex 2.250 -0.100 1.480
vertex 2.170 -0.100 1.480
endloop
endfacet
facet normal 0.000 -1.000 0.000
outer loop
vertex 2.250 -0.100 1.300
vertex 2.170 -0.100 1.480
vertex 2.170 -0.100 1.300
endloop
endfacet
facet normal 0.000 -0.000 -1.000
outer loop
vertex 2.250 0.100 1.300
vertex 2.250 -0.100 1.300
vertex 2.170 -0.100 1.300
endloop
endfacet
facet normal -0.000 0.000 -1.000
outer loop
vertex 2.250 0.100 1.300
vertex 2.170 -0.100 1.300
vertex 2.170 0.100 1.300
endloop
endfacet
facet normal 0.000 0.000 1.000
outer loop
vertex 2.250 0.100 1.480
vertex 2.170 0.100 1.480
vertex 2.170 -0.100 1.480
endloop
endfacet
facet normal 0.000 0.000 1.000
outer loop
vertex 2.250 0.100 1.480
vertex 2.170 -0.100 1.480
vertex 2.250 -0.100 1.480
endloop
endfacet
facet normal 0.707 0.707 -0.000
outer loop
vertex 1.556 1.584 0.000
vertex 1.556 1.584 1.700
vertex 1.584 1.556 1.700
endloop
endfacet
facet normal 0.707 0.707 0.000
outer loop
vertex 1.556 1.584 0.000
vertex 1.584 1.556 1.700
vertex 1.584 1.556 0.000
endloop
endfacet
facet normal -0.707 -0.707 0.000
outer loop
vertex 1.527 1.556 0.000
vertex 1.556 1.527 0.000
vertex 1.556 1.527 1.700
endloop
endfacet
facet normal -0.707 -0.707 0.000
outer loop
vertex 1.527 1.556 0.000
vertex 1.556 1.527 1.700
vertex 1.527 1.556 1.700
endloop
endfacet
facet normal -0.707 0.707 0.000
outer loop
vertex 1.556 1.584 0.000
vertex 1.527 1.556 0.000
vertex 1.527 1.556 1.700
endloop
endfacet
facet normal -0.707 0.707 0.000
outer loop
vertex 1.556 1.584 0.000
vertex 1.527 1.556 1.700
vertex 1.556 1.584 1.700
endloop
endfacet
facet normal 0.707 -0.707 0.000
outer loop
vertex 1.584 1.556 0.000
vertex 1.584 1.556 1.700
vertex 1.556 1.527 1.700
endloop
endfacet
facet normal 0.707 -0.707 0.000
outer loop
vertex 1.584 1.556 0.000
vertex 1.556 1.527 1.700
vertex 1.556 1.527 0.000
endloop
endfacet
facet normal 0.000 0.000 -1.000
outer loop
vertex 1.556 1.584 0.000
vertex 1.584 1.556 0.000
vertex 1.556 1.527 0.000
endloop
endfacet
facet normal 0.000 -0.000 -1.000
outer loop
vertex 1.556 1.584 0.000
vertex 1.556 1.527 0.000
vertex 1.527 1.556 0.000
endloop
endfacet
facet normal 0.000 0.000 1.000
outer loop
vertex 1.556 1.584 1.700
vertex 1.527 1.556 1.700
vertex 1.556 1.527 1.700
endloop
endfacet
facet normal 0.000 0.000 1.000
outer loop
vertex 1.556 1.584 1.700
vertex 1.556 1.527 1.700
vertex 1.584 1.556 1.700
endloop
endfacet
facet normal 0.707 0.707 -0.000
outer loop
vertex 1.520 1.662 1.700
vertex 1.520 1.662 1.880
vertex 1.662 1.520 1.880
endloop
endfacet
facet normal 0.707 0.707 0.000
outer loop
vertex 1.520 1.662 1.700
vertex 1.662 1.520 1.880
vertex 1.662 1.520 1.700
endloop
endfacet
facet normal -0.707 -0.707 0.000
outer loop
vertex 1.464 1.605 1.700
vertex 1.605 1.464 1.700
vertex 1.605 1.464 1.880
endloop
endfacet
facet normal -0.707 -0.707 0.000
outer loop
vertex 1.464 1.605 1.700
vertex 1.605 1.464 1.880
vertex 1.464 1.605 1.880
endloop
endfacet
facet normal -0.707 0.707 0.000
outer loop
vertex 1.520 1.662 1.700
vertex 1.464 1.605 1.700
vertex 1.464 1.605 1.880
endloop
endfacet
facet normal -0.707 0.707 0.000
outer loop
vertex 1.520 1.662 1.700
vertex 1.464 1.605 1.880
vertex 1.520 1.662 1.880
endloop
endfacet
facet normal 0.707 -0.707 0.000
outer loop
vertex 1.662 1.520 1.700
vertex 1.662 1.520 1.880
vertex 1.605 1.464 1.880
endloop
endfacet
facet normal 0.707 -0.707 0.000
outer loop
vertex 1.662 1.520 1.700
vertex 1.605 1.464 1.880
vertex 1.605 1.464 1.700
endloop
endfacet
facet normal 0.000 0.000 -1.000
outer loop
vertex 1.520 1.662 1.700
vertex 1.662 1.520 1.700
vertex 1.605 1.464 1.700
endloop
endfacet
facet normal 0.000 -0.000 -1.000
outer loop
vertex 1.520 1.662 1.700
vertex 1.605 1.464 1.700
vertex 1.464 1.605 1.700
endloop
endfacet
facet normal 0.000 0.000 1.000
outer loop
vertex 1.520 1.662 1.880
vertex 1.464 1.605 1.880
vertex 1.605 1.464 1.880
endloop
endfacet
facet normal 0.000 0.000 1.000
outer loop
vertex 1.520 1.662 1.880
vertex 1.605 1.464 1.880
vertex 1.662 1.520 1.880
endloop
endfacet
facet normal 0.000 1.000 0.000
outer loop
vertex -0.020 2.220 0.000
vertex -0.020 2.220 1.300
vertex 0.020 2.220 1.300
endloop
endfacet
facet normal 0.000 1.000 0.000
outer loop
vertex -0.020 2.220 0.000
vertex 0.020 2.220 1.300
vertex 0.020 2.220 0.000
endloop
endfacet
facet normal 0.000 -1.000 0.000
outer loop
vertex -0.020 2.180 0.000
vertex 0.020 2.180 0.000
vertex 0.020 2.180 1.300
endloop
endfacet
facet normal 0.000 -1.000 0.000
outer loop
vertex -0.020 2.180 0.000
vertex 0.020 2.180 1.300
vertex -0.020 2.180 1.300
endloop
endfacet
facet normal -1.000 0.000 0.000
outer loop
vertex -0.020 2.220 0.000
vertex -0.020 2.180 0.000
vertex -0.020 2.180 1.300
endloop
endfacet
facet normal -1.000 0.000 0.000
outer loop
vertex -0.020 2.220 0.000
vertex -0.020 2.180 1.300
vertex -0.020 2.220 1.300
endloop
endfacet
facet normal 1.000 -0.000 0.000
outer loop
vertex 0.020 2.220 0.000
vertex 0.020 2.220 1.300
vertex 0.020 2.180 1.300
endloop
endfacet
facet normal 1.000 -0.000 0.000
outer loop
vertex 0.020 2.220 0.000
vertex 0.020 2.180 1.300
vertex 0.020 2.180 0.000
endloop
endfacet
facet normal 0.000 0.000 -1.000
outer loop
vertex -0.020 2.220 0.000
vertex 0.020 2.220 0.000
vertex 0.020 2.180 0.000
endloop
endfacet
facet normal 0.000 -0.000 -1.000
outer loop
vertex -0.020 2.220 0.000
vertex 0.020 2.180 0.000
vertex -0.020 2.180 0.000
endloop
endfacet
facet normal 0.000 0.000 1.000
outer loop
vertex -0.020 2.220 1.300
vertex -0.020 2.180 1.300
vertex 0.020 2.180 1.300
endloop
endfacet
facet normal -0.000 0.000 1.000
outer loop
vertex -0.020 2.220 1.300
vertex 0.020 2.180 1.300
vertex 0.020 2.220 1.300
endloop
endfacet
facet normal 0.000 1.000 0.000
outer loop
vertex -0.100 2.250 1.300
vertex -0.100 2.250 1.480
vertex 0.100 2.250 1.480
endloop
endfacet
facet normal 0.000 1.000 0.000
outer loop
vertex -0.100 2.250 1.300
vertex 0.100 2.250 1.480
vertex 0.100 2.250 1.300
endloop
endfacet
facet normal 0.000 -1.000 0.000
outer loop
vertex -0.100 2.170 1.300
vertex 0.100 2.170 1.300
vertex 0.100 2.170 1.480
endloop
endfacet
facet normal 0.000 -1.000 0.000
outer loop
vertex -0.100 2.170 1.300
vertex 0.100 2.170 1.480
vertex -0.100 2.170 1.480
endloop
endfacet
facet normal -1.000 0.000 0.000
outer loop
vertex -0.100 2.250 1.300
vertex -0.100 2.170 1.300
vertex -0.100 2.170 1.480
endloop
endfacet
facet normal -1.000 0.000 0.000
outer loop
vertex -0.100 2.250 1.300
vertex -0.100 2.170 1.480
vertex -0.100 2.250 1.480
endloop
endfacet
facet normal 1.000 -0.000 0.000
outer loop
vertex 0.100 2.250 1.300
vertex 0.100 2.250 1.480
vertex 0.100 2.170 1.480
endloop
endfacet
facet normal 1.000 -0.000 0.000
outer loop
vertex 0.100 2.250 1.300
vertex 0.100 2.170 1.480
vertex 0.100 2.170 1.300
endloop
endfacet
facet normal 0.000 0.000 -1.000
outer loop
vertex -0.100 2.250 1.300
vertex 0.100 2.250 1.300
vertex 0.100 2.170 1.300
endloop
endfacet
facet normal 0.000 -0.000 -1.000
outer loop
vertex -0.100 2.250 1.300
vertex 0.100 2.170 1.300
vertex -0.100 2.170 1.300
endloop
endfacet
facet normal 0.000 0.000 1.000
outer loop
vertex -0.100 2.250 1.480
vertex -0.100 2.170 1.480
vertex 0.100 2.170 1.480
endloop
endfacet
facet normal -0.000 0.000 1.000
outer loop
vertex -0.100 2.250 1.480
vertex 0.100 2.170 1.480
vertex 0.100 2.250 1.480
endloop
endfacet
facet normal -0.707 0.707 0.000
outer loop
vertex -1.584 1.556 0.000
vertex -1.584 1.556 1.700
vertex -1.556 1.584 1.700
endloop
endfacet
facet normal -0.707 0.707 0.000
outer loop
vertex -1.584 1.556 0.000
vertex -1.556 1.584 1.700
vertex -1.556 1.584 0.000
endloop
endfacet
facet normal 0.707 -0.707 0.000
outer loop
vertex -1.556 1.527 0.000
vertex -1.527 1.556 0.000
vertex -1.527 1.556 1.700
endloop
endfacet
facet normal 0.707 -0.707 0.000
outer loop
vertex -1.556 1.527 0.000
vertex -1.527 1.556 1.700
vertex -1.556 1.527 1.700
endloop
endfacet
facet normal -0.707 -0.707 0.000
outer loop
vertex -1.584 1.556 0.000
vertex -1.556 1.527 0.000
vertex -1.556 1.527 1.700
endloop
endfacet
facet normal -0.707 -0.707 0.000
outer loop
vertex -1.584 1.556 0.000
vertex -1.556 1.527 1.700
vertex -1.584 1.556 1.700
endloop
endfacet
facet normal 0.707 0.707 -0.000
outer loop
vertex -1.556 1.584 0.000
vertex -1.556 1.584 1.700
vertex -1.527 1.556 1.700
endloop
endfacet
facet normal 0.707 0.707 0.000
outer loop
vertex -1.556 1.584 0.000
vertex -1.527 1.556 1.700
vertex -1.527 1.556 0.000
endloop
endfacet
facet normal 0.000 0.000 -1.000
outer loop
vertex -1.584 1.556 0.000
vertex -1.556 1.584 0.000
vertex -1.527 1.556 0.000
endloop
endfacet
facet normal 0.000 0.000 -1.000
outer loop
vertex -1.584 1.556 0.000
vertex -1.527 1.556 0.000
vertex -1.556 1.527 0.000
endloop
endfacet
facet normal -0.000 0.000 1.000
outer loop
vertex -1.584 1.556 1.700
vertex -1.556 1.527 1.700
vertex -1.527 1.556 1.700
endloop
endfacet
facet normal 0.000 0.000 1.000
outer loop
vertex -1.584 1.556 1.700
vertex -1.527 1.556 1.700
vertex -1.556 1.584 1.700
endloop
endfacet
facet normal -0.707 0.707 0.000
outer loop
vertex -1.662 1.520 1.700
vertex -1.662 1.520 1.880
vertex -1.520 1.662 1.880
endloop
endfacet
facet normal -0.707 0.707 0.000
outer loop
vertex -1.662 1.520 1.700
vertex -1.520 1.662 1.880
vertex -1.520 1.662 1.700
endloop
endfacet
facet normal 0.707 -0.707 0.000
outer loop
vertex -1.605 1.464 1.700
vertex -1.464 1.605 1.700
vertex -1.464 1.605 1.880
endloop
endfacet
facet normal 0.707 -0.707 0.000
outer loop
vertex -1.605 1.464 1.700
vertex -1.464 1.605 1.880
vertex -1.605 1.464 1.880
endloop
endfacet
facet normal -0.707 -0.707 0.000
outer loop
vertex -1.662 1.520 1.700
vertex -1.605 1.464 1.700
vertex -1.605 1.464 1.880
endloop
endfacet
facet normal -0.707 -0.707 0.000
outer loop
vertex -1.662 1.520 1.700
vertex -1.605 1.464 1.880
vertex -1.662 1.520 1.880
endloop
endfacet
facet normal 0.707 0.707 -0.000
outer loop
vertex -1.520 1.662 1.700
vertex -1.520 1.662 1.880
vertex -1.464 1.605 1.880
endloop
endfacet
facet normal 0.707 0.707 0.000
outer loop
vertex -1.520 1.662 1.700
vertex -1.464 1.605 1.880
vertex -1.464 1.605 1.700
endloop
endfacet
facet normal 0.000 0.000 -1.000
outer loop
vertex -1.662 1.520 1.700
vertex -1.520 1.662 1.700
vertex -1.464 1.605 1.700
endloop
endfacet
facet normal 0.000 0.000 -1.000
outer loop
vertex -1.662 1.520 1.700
vertex -1.464 1.605 1.700
vertex -1.605 1.464 1.700
endloop
endfacet
facet normal -0.000 0.000 1.000
outer loop
vertex -1.662 1.520 1.880
vertex -1.605 1.464 1.880
vertex -1.464 1.605 1.880
endloop
endfacet
facet normal 0.000 0.000 1.000
outer loop
vertex -1.662 1.520 1.880
vertex -1.464 1.605 1.880
vertex -1.520 1.662 1.880
endloop
endfacet
facet normal -1.000 0.000 0.000
outer loop
vertex -2.220 -0.020 0.000
vertex -2.220 -0.020 1.300
vertex -2.220 0.020 1.300
endloop
endfacet
facet normal -1.000 0.000 0.000
outer loop
vertex -2.220 -0.020 0.000
vertex -2.220 0.020 1.300
vertex -2.220 0.020 0.000
endloop
endfacet
facet normal 1.000 0.000 0.000
outer loop
vertex -2.180 -0.020 0.000
vertex -2.180 0.020 0.000
vertex -2.180 0.020 1.300
endloop
endfacet
facet normal 1.000 0.000 0.000
outer loop
vertex -2.180 -0.020 0.000
vertex -2.180 0.020 1.300
vertex -2.180 -0.020 1.300
endloop
endfacet
facet normal -0.000 -1.000 0.000
outer loop
vertex -2.220 -0.020 0.000
vertex -2.180 -0.020 0.000
vertex -2.180 -0.020 1.300
endloop
endfacet
facet normal -0.000 -1.000 0.000
outer loop
vertex -2.220 -0.020 0.000
vertex -2.180 -0.020 1.300
vertex -2.220 -0.020 1.300
endloop
endfacet
facet normal 0.000 1.000 -0.000
outer loop
vertex -2.220 0.020 0.000
vertex -2.220 0.020 1.300
vertex -2.180 0.020 1.300
endloop
endfacet
facet normal 0.000 1.000 0.000
outer loop
vertex -2.220 0.020 0.000
vertex -2.180 0.020 1.300
vertex -2.180 0.020 0.000
endloop
endfacet
facet normal 0.000 0.000 -1.000
outer loop
vertex -2.220 -0.020 0.000
vertex -2.220 0.020 0.000
vertex -2.180 0.020 0.000
endloop
endfacet
facet normal 0.000 0.000 -1.000
outer loop
vertex -2.220 -0.020 0.000
vertex -2.180 0.020 0.000
vertex -2.180 -0.020 0.000
endloop
endfacet
facet normal -0.000 0.000 1.000
outer loop
vertex -2.220 -0.020 1.300
vertex -2.180 -0.020 1.300
vertex -2.180 0.020 1.300
endloop
endfacet
facet normal 0.000 0.000 1.000
outer loop
vertex -2.220 -0.020 1.300
vertex -2.180 0.020 1.300
vertex -2.220 0.020 1.300
endloop
endfacet
facet normal -1.000 0.000 0.000
outer loop
vertex -2.250 -0.100 1.300
vertex -2.250 -0.100 1.480
vertex -2.250 0.100 1.480
endloop
endfacet
facet normal -1.000 0.000 0.000
outer loop
vertex -2.250 -0.100 1.300
vertex -2.250 0.100 1.480
vertex -2.250 0.100 1.300
endloop
endfacet
facet normal 1.000 0.000 0.000
outer loop
vertex -2.170 -0.100 1.300
vertex -2.170 0.100 1.300
vertex -2.170 0.100 1.480
endloop
endfacet
facet normal 1.000 0.000 0.000
outer loop
vertex -2.170 -0.100 1.300
vertex -2.170 0.100 1.480
vertex -2.170 -0.100 1.480
endloop
endfacet
facet normal -0.000 -1.000 0.000
outer loop
vertex -2.250 -0.100 1.300
vertex -2.170 -0.100 1.300
vertex -2.170 -0.100 1.480
endloop
endfacet
facet normal -0.000 -1.000 0.000
outer loop
vertex -2.250 -0.100 1.300
vertex -2.170 -0.100 1.480
vertex -2.250 -0.100 1.480
endloop
endfacet
facet normal 0.000 1.000 -0.000
outer loop
vertex -2.250 0.100 1.300
vertex -2.250 0.100 1.480
vertex -2.170 0.100 1.480
endloop
endfacet
facet normal 0.000 1.000 0.000
outer loop
vertex -2.250 0.100 1.300
vertex -2.170 0.100 1.480
vertex -2.170 0.100 1.300
endloop
endfacet
facet normal 0.000 0.000 -1.000
outer loop
vertex -2.250 -0.100 1.300
vertex -2.250 0.100 1.300
vertex -2.170 0.100 1.300
endloop
endfacet
facet normal 0.000 0.000 -1.000
outer loop
vertex -2.250 -0.100 1.300
vertex -2.170 0.100 1.300
vertex -2.170 -0.100 1.300
endloop
endfacet
facet normal -0.000 0.000 1.000
outer loop
vertex -2.250 -0.100 1.480
vertex -2.170 -0.100 1.480
vertex -2.170 0.100 1.480
endloop
endfacet
facet normal 0.000 0.000 1.000
outer loop
vertex -2.250 -0.100 1.480
vertex -2.170 0.100 1.480
vertex -2.250 0.100 1.480
endloop
endfacet
facet normal -0.707 -0.707 0.000
outer loop
vertex -1.556 -1.584 0.000
vertex -1.556 -1.584 1.700
vertex -1.584 -1.556 1.700
endloop
endfacet
facet normal -0.707 -0.707 0.000
outer loop
vertex -1.556 -1.584 0.000
vertex -1.584 -1.556 1.700
vertex -1.584 -1.556 0.000
endloop
endfacet
facet normal 0.707 0.707 0.000
outer loop
vertex -1.527 -1.556 0.000
vertex -1.556 -1.527 0.000
vertex -1.556 -1.527 1.700
endloop
endfacet
facet normal 0.707 0.707 -0.000
outer loop
vertex -1.527 -1.556 0.000
vertex -1.556 -1.527 1.700
vertex -1.527 -1.556 1.700
endloop
endfacet
facet normal 0.707 -0.707 0.000
outer loop
vertex -1.556 -1.584 0.000
vertex -1.527 -1.556 0.000
vertex -1.527 -1.556 1.700
endloop
endfacet
facet normal 0.707 -0.707 0.000
outer loop
vertex -1.556 -1.584 0.000
vertex -1.527 -1.556 1.700
vertex -1.556 -1.584 1.700
endloop
endfacet
facet normal -0.707 0.707 0.000
outer loop
vertex -1.584 -1.556 0.000
vertex -1.584 -1.556 1.700
vertex -1.556 -1.527 1.700
endloop
endfacet
facet normal -0.707 0.707 0.000
outer loop
vertex -1.584 -1.556 0.000
vertex -1.556 -1.527 1.700
vertex -1.556 -1.527 0.000
endloop
endfacet
facet normal 0.000 0.000 -1.000
outer loop
vertex -1.556 -1.584 0.000
vertex -1.584 -1.556 0.000
vertex -1.556 -1.527 0.000
endloop
endfacet
facet normal 0.000 0.000 -1.000
outer loop
vertex -1.556 -1.584 0.000
vertex -1.556 -1.527 0.000
vertex -1.527 -1.556 0.000
endloop
endfacet
facet normal 0.000 0.000 1.000
outer loop
vertex -1.556 -1.584 1.700
vertex -1.527 -1.556 1.700
vertex -1.556 -1.527 1.700
endloop
endfacet
facet normal 0.000 -0.000 1.000
outer loop
vertex -1.556 -1.584 1.700
vertex -1.556 -1.527 1.700
vertex -1.584 -1.556 1.700
endloop
endfacet
facet normal -0.707 -0.707 0.000
outer loop
vertex -1.520 -1.662 1.700
vertex -1.520 -1.662 1.880
vertex -1.662 -1.520 1.880
endloop
endfacet
facet normal -0.707 -0.707 0.000
outer loop
vertex -1.520 -1.662 1.700
vertex -1.662 -1.520 1.880
vertex -1.662 -1.520 1.700
endloop
endfacet
facet normal 0.707 0.707 0.000
outer loop
vertex -1.464 -1.605 1.700
vertex -1.605 -1.464 1.700
vertex -1.605 -1.464 1.880
endloop
endfacet
facet normal 0.707 0.707 -0.000
outer loop
vertex -1.464 -1.605 1.700
vertex -1.605 -1.464 1.880
vertex -1.464 -1.605 1.880
endloop
endfacet
facet normal 0.707 -0.707 0.000
outer loop
vertex -1.520 -1.662 1.700
vertex -1.464 -1.605 1.700
vertex -1.464 -1.605 1.880
endloop
endfacet
facet normal 0.707 -0.707 0.000
outer loop
vertex -1.520 -1.662 1.700
vertex -1.464 -1.605 1.880
vertex -1.520 -1.662 1.880
endloop
endfacet
facet normal -0.707 0.707 0.000
outer loop
vertex -1.662 -1.520 1.700
vertex -1.662 -1.520 1.880
vertex -1.605 -1.464 1.880
endloop
endfacet
facet normal -0.707 0.707 0.000
outer loop
vertex -1.662 -1.520 1.700
vertex -1.605 -1.464 1.880
vertex -1.605 -1.464 1.700
endloop
endfacet
facet normal 0.000 0.000 -1.000
outer loop
vertex -1.520 -1.662 1.700
vertex -1.662 -1.520 1.700
vertex -1.605 -1.464 1.700
endloop
endfacet
facet normal 0.000 0.000 -1.000
outer loop
vertex -1.520 -1.662 1.700
vertex -1.605 -1.464 1.700
vertex -1.464 -1.605 1.700
endloop
endfacet
facet normal 0.000 -0.000 1.000
outer loop
vertex -1.520 -1.662 1.880
vertex -1.464 -1.605 1.880
vertex -1.605 -1.464 1.880
endloop
endfacet
facet normal 0.000 0.000 1.000
outer loop
vertex -1.520 -1.662 1.880
vertex -1.605 -1.464 1.880
vertex -1.662 -1.520 1.880
endloop
endfacet
facet normal 0.000 -1.000 0.000
outer loop
vertex 0.020 -2.220 0.000
vertex 0.020 -2.220 1.300
vertex -0.020 -2.220 1.300
endloop
endfacet
facet normal 0.000 -1.000 0.000
outer loop
vertex 0.020 -2.220 0.000
vertex -0.020 -2.220 1.300
vertex -0.020 -2.220 0.000
endloop
endfacet
facet normal 0.000 1.000 0.000
outer loop
vertex 0.020 -2.180 0.000
vertex -0.020 -2.180 0.000
vertex -0.020 -2.180 1.300
endloop
endfacet
facet normal 0.000 1.000 -0.000
outer loop
vertex 0.020 -2.180 0.000
vertex -0.020 -2.180 1.300
vertex 0.020 -2.180 1.300
endloop
endfacet
facet normal 1.000 -0.000 0.000
outer loop
vertex 0.020 -2.220 0.000
vertex 0.020 -2.180 0.000
vertex 0.020 -2.180 1.300
endloop
endfacet
facet normal 1.000 -0.000 0.000
outer loop
vertex 0.020 -2.220 0.000
vertex 0.020 -2.180 1.300
vertex 0.020 -2.220 1.300
endloop
endfacet
facet normal -1.000 0.000 0.000
outer loop
vertex -0.020 -2.220 0.000
vertex -0.020 -2.220 1.300
vertex -0.020 -2.180 1.300
endloop
endfacet
facet normal -1.000 0.000 0.000
outer loop
vertex -0.020 -2.220 0.000
vertex -0.020 -2.180 1.300
vertex -0.020 -2.180 0.000
endloop
endfacet
facet normal 0.000 0.000 -1.000
outer loop
vertex 0.020 -2.220 0.000
vertex -0.020 -2.220 0.000
vertex -0.020 -2.180 0.000
endloop
endfacet
facet normal 0.000 0.000 -1.000
outer loop
vertex 0.020 -2.220 0.000
vertex -0.020 -2.180 0.000
vertex 0.020 -2.180 0.000
endloop
endfacet
facet normal 0.000 -0.000 1.000
outer loop
vertex 0.020 -2.220 1.300
vertex 0.020 -2.180 1.300
vertex -0.020 -2.180 1.300
endloop
endfacet
facet normal 0.000 0.000 1.000
outer loop
vertex 0.020 -2.220 1.300
vertex -0.020 -2.180 1.300
vertex -0.020 -2.220 1.300
endloop
endfacet
facet normal 0.000 -1.000 0.000
outer loop
vertex 0.100 -2.250 1.300
vertex 0.100 -2.250 1.480
vertex -0.100 -2.250 1.480
endloop
endfacet
facet normal 0.000 -1.000 0.000
outer loop
vertex 0.100 -2.250 1.300
vertex -0.100 -2.250 1.480
vertex -0.100 -2.250 1.300
endloop
endfacet
facet normal 0.000 1.000 0.000
outer loop
vertex 0.100 -2.170 1.300
vertex -0.100 -2.170 1.300
vertex -0.100 -2.170 1.480
endloop
endfacet
facet normal 0.000 1.000 -0.000
outer loop
vertex 0.100 -2.170 1.300
vertex -0.100 -2.170 1.480
vertex 0.100 -2.170 1.480
endloop
endfacet
facet normal 1.000 -0.000 0.000
outer loop
vertex 0.100 -2.250 1.300
vertex 0.100 -2.170 1.300
vertex 0.100 -2.170 1.480
endloop
endfacet
facet normal 1.000 -0.000 0.000
outer loop
vertex 0.100 -2.250 1.300
vertex 0.100 -2.170 1.480
vertex 0.100 -2.250 1.480
endloop
endfacet
facet normal -1.000 0.000 0.000
outer loop
vertex -0.100 -2.250 1.300
vertex -0.100 -2.250 1.480
vertex -0.100 -2.170 1.480
endloop
endfacet
facet normal -1.000 0.000 0.000
outer loop
vertex -0.100 -2.250 1.300
vertex -0.100 -2.170 1.480
vertex -0.100 -2.170 1.300
endloop
endfacet
facet normal 0.000 0.000 -1.000
outer loop
vertex 0.100 -2.250 1.300
vertex -0.100 -2.250 1.300
vertex -0.100 -2.170 1.300
endloop
endfacet
facet normal 0.000 0.000 -1.000
outer loop
vertex 0.100 -2.250 1.300
vertex -0.100 -2.170 1.300
vertex 0.100 -2.170 1.300
endloop
endfacet
facet normal 0.000 -0.000 1.000
outer loop
vertex 0.100 -2.250 1.480
vertex 0.100 -2.170 1.480
vertex -0.100 -2.170 1.480
endloop
endfacet
facet normal 0.000 0.000 1.000
outer loop
vertex 0.100 -2.250 1.480
vertex -0.100 -2.170 1.480
vertex -0.100 -2.250 1.480
endloop
endfacet
facet normal 0.707 -0.707 0.000
outer loop
vertex 1.584 -1.556 0.000
vertex 1.584 -1.556 1.700
vertex 1.556 -1.584 1.700
endloop
endfacet
facet normal 0.707 -0.707 0.000
outer loop
vertex 1.584 -1.556 0.000
vertex 1.556 -1.584 1.700
vertex 1.556 -1.584 0.000
endloop
endfacet
facet normal -0.707 0.707 0.000
outer loop
vertex 1.556 -1.527 0.000
vertex 1.527 -1.556 0.000
vertex 1.527 -1.556 1.700
endloop
endfacet
facet normal -0.707 0.707 0.000
outer loop
vertex 1.556 -1.527 0.000
vertex 1.527 -1.556 1.700
vertex 1.556 -1.527 1.700
endloop
endfacet
facet normal 0.707 0.707 0.000
outer loop
vertex 1.584 -1.556 0.000
vertex 1.556 -1.527 0.000
vertex 1.556 -1.527 1.700
endloop
endfacet
facet normal 0.707 0.707 -0.000
outer loop
vertex 1.584 -1.556 0.000
vertex 1.556 -1.527 1.700
vertex 1.584 -1.556 1.700
endloop
endfacet
facet normal -0.707 -0.707 0.000
outer loop
vertex 1.556 -1.584 0.000
vertex 1.556 -1.584 1.700
vertex 1.527 -1.556 1.700
endloop
endfacet
facet normal -0.707 -0.707 0.000
outer loop
vertex 1.556 -1.584 0.000
vertex 1.527 -1.556 1.700
vertex 1.527 -1.556 0.000
endloop
endfacet
facet normal -0.000 0.000 -1.000
outer loop
vertex 1.584 -1.556 0.000
vertex 1.556 -1.584 0.000
vertex 1.527 -1.556 0.000
endloop
endfacet
facet normal 0.000 0.000 -1.000
outer loop
vertex 1.584 -1.556 0.000
vertex 1.527 -1.556 0.000
vertex 1.556 -1.527 0.000
endloop
endfacet
facet normal 0.000 0.000 1.000
outer loop
vertex 1.584 -1.556 1.700
vertex 1.556 -1.527 1.700
vertex 1.527 -1.556 1.700
endloop
endfacet
facet normal 0.000 0.000 1.000
outer loop
vertex 1.584 -1.556 1.700
vertex 1.527 -1.556 1.700
vertex 1.556 -1.584 1.700
endloop
endfacet
facet normal 0.707 -0.707 0.000
outer loop
vertex 1.662 -1.520 1.700
vertex 1.662 -1.520 1.880
vertex 1.520 -1.662 1.880
endloop
endfacet
facet normal 0.707 -0.707 0.000
outer loop
vertex 1.662 -1.520 1.700
vertex 1.520 -1.662 1.880
vertex 1.520 -1.662 1.700
endloop
endfacet
facet normal -0.707 0.707 0.000
outer loop
vertex 1.605 -1.464 1.700
vertex 1.464 -1.605 1.700
vertex 1.464 -1.605 1.880
endloop
endfacet
facet normal -0.707 0.707 0.000
outer loop
vertex 1.605 -1.464 1.700
vertex 1.464 -1.605 1.880
vertex 1.605 -1.464 1.880
endloop
endfacet
facet normal 0.707 0.707 0.000
outer loop
vertex 1.662 -1.520 1.700
vertex 1.605 -1.464 1.700
vertex 1.605 -1.464 1.880
endloop
endfacet
facet normal 0.707 0.707 -0.000
outer loop
vertex 1.662 -1.520 1.700
vertex 1.605 -1.464 1.880
vertex 1.662 -1.520 1.880
endloop
endfacet
facet normal -0.707 -0.707 0.000
outer loop
vertex 1.520 -1.662 1.700
vertex 1.520 -1.662 1.880
vertex 1.464 -1.605 1.880
endloop
endfacet
facet normal -0.707 -0.707 0.000
outer loop
vertex 1.520 -1.662 1.700
vertex 1.464 -1.605 1.880
vertex 1.464 -1.605 1.700
endloop
endfacet
facet normal 0.000 0.000 -1.000
outer loop
vertex 1.662 -1.520 1.700
vertex 1.520 -1.662 1.700
vertex 1.464 -1.605 1.700
endloop
endfacet
facet normal -0.000 0.000 -1.000
outer loop
vertex 1.662 -1.520 1.700
vertex 1.464 -1.605 1.700
vertex 1.605 -1.464 1.700
endloop
endfacet
facet normal 0.000 0.000 1.000
outer loop
vertex 1.662 -1.520 1.880
vertex 1.605 -1.464 1.880
vertex 1.464 -1.605 1.880
endloop
endfacet
facet normal 0.000 0.000 1.000
outer loop
vertex 1.662 -1.520 1.880
vertex 1.464 -1.605 1.880
vertex 1.520 -1.662 1.880
endloop
endfacet
endsolid rig
```

## 📫 Find me

[splatIV website](https://capture.wascape.com)
