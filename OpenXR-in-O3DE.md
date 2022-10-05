> **Note**
>
> This page is work in progress...
>
> `XR` and `OpenXRVk` gems are still in **experimental** phase and in early stages of development. Features, workflows, APIs and code are subject to change.

OpenXR is a royalty-free, open standard that provides high-performance access to Augmented Reality (AR) and Virtual Reality (VR)—collectively known as XR—platforms and devices. OpenXR can be seen as a mechanism for interacting with VR/AR systems in a platform-agnostic way.

The gems `XR` and `OpenXRVk` provide an integration of OpenXR library into O3DE. `XR` gem is an abstraction layer for any XR platform and `OpenXRVk` gem provides an OpenXR implementation using Vulkan as render backend.

# Features
- O3DE supports running OpenXR in two ways:
  - Running on PC and transmitted to OpenXR device using tethered (Link) connection.
  - Running natively on OpenXR device.
- O3DE editor's game mode running on OpenXR device (tethered connection only).
- O3DE game launcher running on OpenXR device.
- Support for Meta Quest 2.
- Head & Hand pose information.
- Controller input state.
- Haptic Response.

# System requirements
- Windows PC with [O3DE system requirements](https://www.o3de.org/docs/welcome-guide/requirements/).
- Meta Quest 2 with [development mode enabled](https://developer.oculus.com/documentation/native/android/mobile-device-setup/#enable-developer-mode).

# How to set up the environment

- Sync to o3de repo
- Sync to o3de-extras repo
- Register `XR` and `OpenXRVk` gems within O3DE

# How to enable XR gems

- Enable `XR` and `OpenXRVk` gems in your project as usual.
- There is a sample project [here](https://github.com/aws-lumberyard-dev/o3de-extras/tree/main/Projects/OpenXRTest) called `OpenXRTest` which is already setup with `XR` and `OpenXRVk` gems enabled and provides a level called `XR_Office`.

# How to build and run OpenXR using tethered connection

## Build steps
- Build PC as usual.

## Running OpenXR with the Editor
- Connect Meta Quest 2 to the PC and enable Link mode.
- Run Editor with the command line options `-rhi=vulkan -openxr=enable`
- Open a level.
- Enter game mode.
- The level will be rendered in both PC and Meta Quest 2.
- Pressing ESC key will exit game mode and stop rendering on Meta Quest 2.

## Running OpenXR with Game launcher
- Connect Meta Quest 2 to the PC and enable Link mode.
- Run game launcher with the command line options `-rhi=vulkan -openxr=enable`
  > **Note**
  > Make sure a setreg file indicates the start up level.
- The level will be executed in both PC and Meta Quest 2.

# How to build and run OpenXR natively on Meta Quest 2

## Build steps
- Download the [Oculus OpenXR Mobile SDK](https://developer.oculus.com/downloads/native-android/) and unzip it here `OpenXRVk\External\OculusOpenXRMobileSDK`.
- Build Android using `--oculus-project` option if the target device is Meta Quest 2.

> **Note**
>
> To target XR devices other than Meta Quest 2, build android as usual without the `--oculus-project` option. This has only been tested that it builds successfully.

## Running app
- Connect Meta Quest 2 to the PC and deploy android build as usual.
- Run app with the command line options `-openxr=enable` <-- Not possible at the moment without changing code! Urgent to fix!
  > **Note**
  > Make sure a setreg file indicates the start up level.
