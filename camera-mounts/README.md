# Camera Mounts

<img width="600" alt="Anvil camera mounts" src="camera-mounts.png" />

The camera mounts Anvil ships on its robots, for the [Anvil 60 FPS camera](https://anvil.bot) and the Intel RealSense
D405. Use them to print a replacement, or as a starting point for your own mount.

## CAD Files

All CAD files, STEP format, are in [`cad/`](cad):

| File | Robot | Position | Camera |
|---|---|---|---|
| `openarm-wrist-camera-mount.stp` | OpenArm | Wrist (one per arm) | Anvil camera |
| `openarm-chest-camera-mount.stp` | OpenArm | Chest | Anvil camera |
| `openarm-chest-camera-mount-insert.stp` | OpenArm | Chest | Anvil camera |
| `openarm-waist-camera-mount.stp` | OpenArm | Waist | Anvil camera |
| `openyam-wrist-camera-mount.stp` | OpenYAM | Wrist (one per arm) | Anvil camera |
| `openyam-wrist-d405-mount-bracket.stp` | OpenYAM | Wrist | RealSense D405 |
| `openyam-wrist-d405-mount-gripper-adapter.stp` | OpenYAM | Wrist | RealSense D405 |
| `openyam-scene-camera-plate.stp` | OpenYAM | Scene camera, on the camera pole | Anvil camera |

The OpenArm chest mount is two pieces: the mount and an insert that fits into it. The D405 wrist mount is also two pieces: the gripper adapter bolts to the gripper, and the bracket bolts to the adapter.

## Assembly

- **Anvil camera, wrist mounts:** fasten the camera to the mount with the two M3x6 screws that come with it.
- **D405 wrist mount:** 3x M3x12 screws attach the gripper adapter to the gripper, 2x M3x12 screws attach the
  bracket to the gripper adapter, and 2x M3x8 screws attach the D405 to the bracket.

## License

The CAD files in [`cad/`](cad) are under the CERN Open Hardware License Version 2 - Strongly Reciprocal
([`cad/LICENSE`](cad/LICENSE)).

Copyright 2026 Anvil Robotics
