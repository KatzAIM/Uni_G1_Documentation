# Unitree G1 EDU (23-DOF) Python SDK Guide

This guide covers our robot, the **Unitree G1 EDU with 23 degrees of freedom and an NVIDIA Jetson on board**. Other G1 versions are mentioned only where mixing them up would cause trouble.

Checked in December 2026 against [unitree_sdk2_python](https://github.com/unitreerobotics/unitree_sdk2_python) 1.0.1, commit `814556d`. To try code without the robot, use the [MuJoCo simulation guide](https://katzaim.github.io/unitree_mujoco_g1_docs/).

## Overview

![G1 EDU 23-DOF system overview: your PC, the two on-board computers, sensors, battery and motors](overview.jpg)

### Two ways to control the robot

| | High level | Low level |
|---|---|---|
| What you send | "Walk forward", "wave", "say this" | A position, speed, torque and gains for each motor |
| Who keeps balance | Unitree's controller on PC1 | You |
| How | Services `sport`, `arm`, `voice` | Topics `rt/lowcmd`, `rt/lowstate` |
| Works in MuJoCo | No | Yes |

Start with the high-level services. In between sits `rt/arm_sdk`, which lets you move the arms joint by joint while PC1 keeps walking and balancing.

### Hardware

| Part | Our robot |
|---|---|
| Joints | 23: legs 6 + 6, waist 1, arms 5 + 5 |
| Size and weight | 1320 x 450 x 200 mm standing, about 35 kg |
| PC1, motion control | `192.168.123.161`, closed to users |
| PC2, your on-board computer | `192.168.123.164`, NVIDIA Jetson Orin NX, SSH access |
| LiDAR | Livox Mid-360, `192.168.123.120` |
| Depth camera | Intel RealSense D435i, in the head |
| Battery | 13-cell lithium, 9000 mAh, about 2 hours |

Check two of these on your own unit. Run `cat /proc/device-tree/model` on PC2 to see the exact Jetson model. The distributor's manual gives the LiDAR address as `.120`, but some community guides say `.20`.

### Watch out: there are several G1 versions

![The 23-DOF and 29-DOF robots side by side, with the six joints that only the 29-DOF robot has](images/g1_23_vs_29.jpg)

| Topic | 23-DOF EDU (ours) | 29-DOF |
|---|---|---|
| Waist | Yaw only | Yaw, roll, pitch |
| Each arm | 5 joints, wrist roll only | 7 joints, wrist roll, pitch, yaw |
| Motor numbers | 0–12, 15–19, 22–26 | 0–28 |
| Arm example to use | `g1_arm5_sdk_dds_example.py` | `g1_arm7_sdk_dds_example.py` |
| MuJoCo scene | `scene_23dof.xml` | `scene_29dof.xml` |

- **Motor numbers have gaps.** The 23-DOF robot uses the 29-DOF numbering and leaves 13, 14, 20, 21, 27 and 28 empty. The left arm starts at 15, not 13.
- **Policies do not transfer.** A controller trained for 29 joints will not run on this robot without changes.
- **The basic G1 also has 23 joints**, but Unitree does not support custom development on it. Only the EDU does.
- **A 29-DOF robot can have its waist locked.** Waist roll and pitch are then unavailable there too.

### Recent SDK changes

| Date | Change |
|---|---|
| 2026-07-13 | `LocoClient` gained `SetSpeedMode`, `SwitchToUserCtrl` and `SwitchToInternalCtrl` |
| 2026-06-17 | `LocoClient` gained `GetFsmId` |
| 2026-04-20 | `LocoClient.Start()` now sends state 500. It used to send 200 |

## Setup

### Install on your PC

Use Linux with **Python 3.10**. The SDK needs `cyclonedds` 0.10.2, which has ready-made packages only for Python 3.7 to 3.10 on x86-64 Linux. With a newer Python you have to compile CycloneDDS yourself.

```bash
conda create -n g1 python=3.10 -y
conda activate g1

git clone https://github.com/unitreerobotics/unitree_sdk2_python.git
cd unitree_sdk2_python
pip install -e .
```

Test the install:

```bash
python3 -c "from unitree_sdk2py.g1.loco.g1_loco_client import LocoClient; print('ok')"
```

### Install on the Jetson (PC2)

There is no ready-made `cyclonedds` package for ARM Linux, so build it first:

```bash
cd ~
git clone https://github.com/eclipse-cyclonedds/cyclonedds -b releases/0.10.x
cd cyclonedds && mkdir build install && cd build
cmake .. -DCMAKE_INSTALL_PREFIX=../install
cmake --build . --target install

export CYCLONEDDS_HOME=~/cyclonedds/install
cd ~
git clone https://github.com/unitreerobotics/unitree_sdk2_python.git
cd unitree_sdk2_python
pip3 install -e .
```

The same steps fix `Could not locate cyclonedds` on any machine.

### Connect to the robot

1. Plug an Ethernet cable from your PC into the robot.
2. Find the name of that network interface with `ip -br a`. It looks like `eth0` or `enp3s0`.
3. Give it an address on the robot's network. Do not reuse `.161`, `.164` or the LiDAR's address.

    ```bash
    sudo ip addr add 192.168.123.200/24 dev <interface>
    sudo ip link set <interface> up
    ```

4. Check that both computers answer:

    ```bash
    ping -c 3 192.168.123.161   # PC1, runs the services you will call
    ping -c 3 192.168.123.164   # PC2, the Jetson
    ```

This address is lost on reboot. For a permanent one, set it in your network settings.

If your code runs on the Jetson itself, skip these steps and use the interface that already has `192.168.123.164`.

### Start every program like this

Call `ChannelFactoryInitialize` once, before creating any client.

```python
import sys
from unitree_sdk2py.core.channel import ChannelFactoryInitialize

if len(sys.argv) < 2:
    sys.exit(f"Usage: python3 {sys.argv[0]} <network interface>")

# 0 is the real robot. The simulator uses domain 1.
ChannelFactoryInitialize(0, sys.argv[1])
```

Then create a client, set a timeout and call `Init()`. The default timeout is only 1 second, so set it to 10.

## Start-up and safety

**Emergency stop: hold L2 and press B.** The robot enters damping mode and sinks to the ground, so someone should hold it, or it should hang from a frame.

- Keep people and objects out of reach. The robot can step or swing its arms at any time.
- Hang the robot from a frame for anything low level, and for the first run of new code.
- Keep the remote in someone's hands whenever code is running.

### Switching on

1. Seat or hang the robot. Press the battery button once, then hold it for more than 2 seconds.
2. Wait about 1 minute until the joints go loose. This is zero torque mode.
3. Press **L2 + B** for damping mode.
4. Hold the robot by the shoulders and press **L2 + UP**. It straightens up.
5. With its feet on the ground, press **R2 + A**. It now balances and accepts walking commands.

### Remote control

| Buttons | Mode |
|---|---|
| L2 + B | Damping. Also the emergency stop |
| L2 + UP | Ready. The robot straightens up and locks its joints |
| R2 + A | Main operation: balance and walk |
| L2 + LEFT | Sit |
| L2 + A | Squat, or stand up from a squat |
| L2 + X | Stand up from lying down |
| L2 + Y | Zero torque. All joints go loose |
| L2 + R2 | Debug mode, needed for low-level control |

These apply from firmware 1.0.4. Older firmware (1.0.2) uses **L1 + A** for damping and **R1 + X** to walk, so check the stop button on your robot before you need it. The table comes from the distributor's manual listed under [Sources](#sources).

### Switching off

Sit or hang the robot first. Press **L2 + B**, then hold the battery button for more than 2 seconds.

## Locomotion

Service `sport`, class `LocoClient`. Put the robot in main operation mode (**R2 + A**) first.

```python
from unitree_sdk2py.g1.loco.g1_loco_client import LocoClient

loco = LocoClient()
loco.SetTimeout(10.0)
loco.Init()
```

### Moving

| Method | What it does | Returns |
|---|---|---|
| `Move(vx, vy, vyaw, continous_move=False)` | Walk for 1 second, or until told otherwise if `continous_move=True` | Nothing |
| `SetVelocity(vx, vy, omega, duration=1.0)` | The same, with your own duration in seconds | Code |
| `StopMove()` | Set speed to zero | Nothing |

`vx` is forward and `vy` is left, in m/s. `vyaw` and `omega` turn left, in rad/s. `continous_move` is spelled that way in the SDK. Unitree's example uses 0.3 for each, which is a good first value.

With `continous_move=True` the robot keeps walking even if your program crashes. Prefer `SetVelocity` with a short duration, sent repeatedly.

### Posture

| Method | What it does | State sent |
|---|---|---|
| `Damp()` | Damping mode. **The robot sinks to the ground** | 1 |
| `Start()` | Main operation control | 500 |
| `Squat2StandUp()`, `StandUp2Squat()` | Both send the same command, which toggles squat and stand | 706 |
| `Lie2StandUp()` | Stand up from lying face up, on hard, flat ground that is not slippery | 702 |
| `Sit()` | Sit down | 3 |
| `ZeroTorque()` | All joints go loose. **The robot falls if not supported** | 0 |
| `HighStand()`, `LowStand()` | Stand as tall or as low as possible | |
| `SetStandHeight(height)` | Set the standing height | |
| `BalanceStand(mode)`, `SetBalanceMode(mode)` | Set the balance mode | |

Unitree's example calls `Damp()` and waits 0.5 s before `Squat2StandUp()` and `Lie2StandUp()`.

### Gestures

| Method | What it does |
|---|---|
| `WaveHand(turn_flag=False)` | Wave. With `True`, turn around while waving |
| `ShakeHand(stage=-1)` | First call holds out the hand, second call takes it back. `0` and `1` choose the stage directly |

### State and control

| Method | What it does | Returns |
|---|---|---|
| `GetFsmId()` | Read the current state | `(code, state)` |
| `SetFsmId(id)` | Switch to a state from the table above | Code |
| `SetTaskId(id)` | Start an arm task. Used by the gestures | Code |
| `SetSpeedMode(mode)` | Set the speed mode. Unitree does not document the values | Code |
| `SwitchToUserCtrl()` | Hand control to your program | Code |
| `SwitchToInternalCtrl(mode)` | Hand control back. `mode` is `InternalFsmMode.LAST`, `PASSIVE` or `WALKRUN` | Code |

**Most shortcut methods hide errors.** `Move`, `Damp`, `Start` and the other shortcuts throw the result code away. Use `SetVelocity` and `SetFsmId` when you need to know if a command was accepted.

**Known problem on firmware 1.5.3.** One user with a 29-DOF EDU+ reports that `SetVelocity` and `SetFsmId` return 0 but the robot does not move, while the remote works. See [issue 170](https://github.com/unitreerobotics/unitree_sdk2_python/issues/170). If you see this, compare `GetFsmId()` before and after the command.

## Arms

### Ready-made actions

Service `arm`, class `G1ArmActionClient`.

```python
from unitree_sdk2py.g1.arm.g1_arm_action_client import G1ArmActionClient, action_map

arm = G1ArmActionClient()
arm.SetTimeout(10.0)
arm.Init()
```

| Method | What it does | Returns |
|---|---|---|
| `ExecuteAction(action_id)` | Run an action | Code |
| `GetActionList()` | List the actions this robot supports | `(code, list)` |

Look up IDs by name with `action_map["clap"]`.

| Finishes by itself | ID | Holds until released | ID |
|---|---|---|---|
| `two-hand kiss` | 11 | `hands up` | 15 |
| `left kiss` | 12 | `high five` | 18 |
| `right kiss` | 13 | `hug` | 19 |
| `clap` | 17 | `heart` | 20 |
| `face wave` | 25 | `right heart` | 21 |
| `high wave` | 26 | `reject` | 22 |
| | | `right hand up` | 23 |
| | | `x-ray` | 24 |
| | | `shake hand` | 27 |

After an action from the right-hand column, wait about 2 seconds and send `release arm` (99). The grouping follows Unitree's example. Run `GetActionList()` once on your robot, because the list can depend on the version and firmware.

### Moving arm joints yourself

Publish to `rt/arm_sdk` to control the arms and waist while PC1 keeps the legs balanced. The message is the same `LowCmd_` used for low-level control.

- **Slot 29 is the blend weight**, not a motor. Set `motor_cmd[29].q` to 1 to take over the arms and lower it slowly to 0 to give them back.
- Use the 23-DOF arm numbers: 15–19 left, 22–26 right, 12 for waist yaw.
- Start from the current angles in `rt/lowstate` and move gradually.

Run Unitree's example for 5-joint arms:

```bash
python3 example/g1/high_level/g1_arm5_sdk_dds_example.py <interface>
```

![The poses in the arm example: zero pose, halfway, and arms raised to the sides](images/g1_arm_sdk_poses.jpg)

It moves to the zero pose in 3 s, raises the arms to the sides, lowers them, then releases control. The arms reach well outside the body, so clear the space first.

## Audio and lights

Service `voice`, class `AudioClient`.

```python
from unitree_sdk2py.g1.audio.g1_audio_client import AudioClient

audio = AudioClient()
audio.SetTimeout(10.0)
audio.Init()
```

| Method | What it does | Returns |
|---|---|---|
| `TtsMaker(text, speaker_id)` | Speak text. Unitree's example uses speaker 0 | Code |
| `LedControl(R, G, B)` | Set the light colour, 0–255 each | Code |
| `SetVolume(volume)` | Set the volume, 0–100 | Code |
| `GetVolume()` | Read the volume | `(code, data)` |
| `PlayStream(app_name, stream_id, pcm_data)` | Play raw audio | `(code, data)` |
| `PlayStop(app_name)` | Stop playback | Always 0 |

`TtsMaker` returns before the robot has finished speaking, so wait before the next sentence.

Audio for `PlayStream` must be **16 kHz, mono, 16-bit**. Send long audio in pieces. Unitree's helper sends 96,000 bytes (3 seconds) at a time:

```bash
cd example/g1/audio
python3 g1_audio_client_play_wav.py <interface> test.wav
```

## Low-level control

You command each motor yourself, and nothing keeps the robot upright. **Try it in the [simulator](https://katzaim.github.io/unitree_mujoco_g1_docs/) first, then hang the real robot from a frame.**

### Motor numbers

![Motor numbers of the 23-DOF G1 shown on the robot](images/g1_23dof_joints.jpg)

| Left leg | | Right leg | | Waist | | Left arm | | Right arm | |
|---|---|---|---|---|---|---|---|---|---|
| hip pitch | 0 | hip pitch | 6 | yaw | 12 | shoulder pitch | 15 | shoulder pitch | 22 |
| hip roll | 1 | hip roll | 7 | | | shoulder roll | 16 | shoulder roll | 23 |
| hip yaw | 2 | hip yaw | 8 | | | shoulder yaw | 17 | shoulder yaw | 24 |
| knee | 3 | knee | 9 | | | elbow | 18 | elbow | 25 |
| ankle pitch | 4 | ankle pitch | 10 | | | wrist roll | 19 | wrist roll | 26 |
| ankle roll | 5 | ankle roll | 11 | | | | | | |

Some Unitree files list the 23-DOF joints as 0–22 without gaps. **Do not use that numbering in commands.** In it, 18 is the right shoulder, but motor 18 is really the left elbow.

### Message fields

G1 uses the `unitree_hg` messages. Code written for Go2 or H1 uses `unitree_go` and will not work.

| Field | Meaning |
|---|---|
| `mode_pr` | 0: command ankle pitch and roll. 1: command the two ankle motors (A and B) directly |
| `mode_machine` | Robot type. Copy the value from `rt/lowstate`, do not make one up |
| `motor_cmd[i].mode` | 1 on, 0 off |
| `motor_cmd[i].q`, `.dq` | Target angle in rad and speed in rad/s |
| `motor_cmd[i].kp`, `.kd` | Stiffness and damping |
| `motor_cmd[i].tau` | Extra torque in N·m |
| `crc` | Checksum. Set it last, with `CRC().Crc(cmd)` |

The motor applies `tau + kp * (q - angle) + kd * (dq - speed)`.

### Before sending commands

PC1 must stop controlling the motors, or the two will fight. Either enter debug mode on the remote (**L2 + R2**) or release it in code:

```python
import time
from unitree_sdk2py.comm.motion_switcher.motion_switcher_client import MotionSwitcherClient

switcher = MotionSwitcherClient()
switcher.SetTimeout(5.0)
switcher.Init()

while True:
    code, result = switcher.CheckMode()
    if code != 0:
        raise SystemExit(f"Cannot reach the robot, error {code}")
    if not result["name"]:   # empty name means PC1 has let go
        break
    switcher.ReleaseMode()
    time.sleep(1)
```

Balance stops at that moment, so the robot must already be hanging.

Unitree's `example/g1/low_level/g1_low_level_example.py` shows a full 500 Hz control loop. It is written for 29 motors, and its own comments mark 13, 14, 20, 21, 27 and 28 as invalid on the 23-DOF robot. For a version with only our 23 joints, see `hold_pose.py` in the MuJoCo guide.

## Examples

Each one is a complete program. Run it with your network interface, for example `python3 walk.py enp3s0`.

### Walk, stop and wave

```python
import sys
import time
from unitree_sdk2py.core.channel import ChannelFactoryInitialize
from unitree_sdk2py.g1.loco.g1_loco_client import LocoClient

ChannelFactoryInitialize(0, sys.argv[1])
loco = LocoClient()
loco.SetTimeout(10.0)
loco.Init()

code, state = loco.GetFsmId()
if code != 0:
    sys.exit(f"Cannot reach the robot, error {code}")
print("Current state:", state)

input("Clear the space in front of the robot, then press Enter")
code = loco.SetVelocity(0.3, 0.0, 0.0, duration=2.0)   # about 0.6 m
print("SetVelocity returned", code)
time.sleep(2.5)

loco.StopMove()
loco.WaveHand()
```

### Shake hands

```python
import sys
import time
from unitree_sdk2py.core.channel import ChannelFactoryInitialize
from unitree_sdk2py.g1.arm.g1_arm_action_client import G1ArmActionClient, action_map

ChannelFactoryInitialize(0, sys.argv[1])
arm = G1ArmActionClient()
arm.SetTimeout(10.0)
arm.Init()

print("Supported actions:", arm.GetActionList())
print("shake hand returned", arm.ExecuteAction(action_map["shake hand"]))
time.sleep(2)
arm.ExecuteAction(action_map["release arm"])
```

### Speak and change the light

```python
import sys
import time
from unitree_sdk2py.core.channel import ChannelFactoryInitialize
from unitree_sdk2py.g1.audio.g1_audio_client import AudioClient

ChannelFactoryInitialize(0, sys.argv[1])
audio = AudioClient()
audio.SetTimeout(10.0)
audio.Init()

audio.SetVolume(70)
audio.TtsMaker("Hello, I am the G1 robot.", 0)
time.sleep(4)
audio.LedControl(0, 0, 255)
```

### Unitree's own examples

Run these from the `unitree_sdk2_python` folder. Type `list` in the first two to see the options.

| File in `example/g1/` | Shows |
|---|---|
| `high_level/g1_loco_client_example.py` | Walking, posture, gestures |
| `high_level/g1_arm_action_example.py` | All arm actions |
| `high_level/g1_arm5_sdk_dds_example.py` | Arm joints, 23-DOF |
| `audio/g1_audio_client_example.py` | Speech, volume, lights |
| `low_level/g1_low_level_example.py` | All motors. Hang the robot first |

## Troubleshooting

| Problem | What to check |
|---|---|
| `Could not locate cyclonedds` | Python is newer than 3.10, or you are on the Jetson. Build CycloneDDS as shown in [Setup](#setup) |
| Error 3102 on every call | Nothing answers. Check the cable, your IP address, the interface name, and that the domain is 0. You also get this when calling high-level services in the simulator |
| Error 3104 | The robot received the call but did not answer in time. Raise `SetTimeout` |
| Code is 0 but nothing moves | Wrong mode. Press R2 + A and compare `GetFsmId()` before and after |
| Low-level commands make the robot jerk | PC1 is still in control. Release it first |
| The wrong arm joint moves | You are using the 0–22 numbering. See [Motor numbers](#motor-numbers) |

### Error codes

| Code | Meaning |
|---|---|
| 0 | OK |
| 3001 | Unknown error |
| 3102 | Request could not be sent |
| 3103 | Function not registered. Did you call `Init()`? |
| 3104 | Timed out |
| 3105, 3106 | Reply did not match, or was damaged |
| 3107 | Control lease not valid |
| 3201, 3202 | Error inside the robot's service |
| 3203 | This firmware does not have that function |
| 3204 | Wrong parameter |
| 3205–3207 | Another program holds control |

## Sources

- [unitree_sdk2_python](https://github.com/unitreerobotics/unitree_sdk2_python): all classes, methods, error codes and examples
- [Unitree developer documentation](https://support.unitree.com/home/en/G1_developer)
- [Weston Robot G1 guide](https://westonrobot.github.io/docs-legacy/robot_user_guide/unitree/g1.html): specifications, computers
- [MYBOTSHOP G1 user manual (PDF)](https://www.docs.mybotshop.de/downloads/G1_User_Manual.pdf): start-up, remote buttons, addresses
- [LeRobot G1 page](https://huggingface.co/docs/lerobot/en/unitree_g1): confirms the empty motor slots on the 23-DOF robot

Robot images are rendered in MuJoCo from Unitree's own 3D model. The remote and start-up steps come from the sources above and have not been re-tested on our robot.
