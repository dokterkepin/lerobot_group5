# SO-101 Quick Run

```bash
conda activate lerobot
cd ~/University/NTNU/robotics/lerobot
```
Run everything from this folder.

## Device names (udev)

Fixed names, set by udev rules:

| Device | Name |
|---|---|
| Follower arm | `/dev/so101_follower` |
| Leader arm | `/dev/so101_leader` |
| Table camera | `/dev/video_table` |
| Wrist camera | `/dev/video_wrist` |

Arms work in any USB port. Cameras are matched by USB port, so keep each in its own port.
Check: `ls -l /dev/so101_* /dev/video_*`

## Find port / cameras

```bash
lerobot-find-port            # unplug/replug the arm when asked
lerobot-find-cameras opencv  # test images saved in outputs/captured_images/
```

## Files

| What | Path |
|---|---|
| Diffusion policy | `outputs/train/so101_dp_model/best` |
| SmolVLA policy | `outputs/train/smolvla_assembled` |
| Follower calibration | `robot_info/so_follower/my_follower_arm.json` |
| Leader calibration | `robot_info/so_leader/my_leader_arm.json` |

If a calibration prompt appears, press **ENTER**. Never type `c`.

## Teleoperation

```bash
lerobot-teleoperate \
  --robot.type=so101_follower \
  --robot.port=/dev/so101_follower \
  --robot.id=my_follower_arm \
  --robot.calibration_dir=robot_info/so_follower \
  --robot.use_degrees=true \
  --robot.cameras="{ table: {type: opencv, index_or_path: /dev/video_table, width: 640, height: 480, fps: 30, fourcc: MJPG}, wrist: {type: opencv, index_or_path: /dev/video_wrist, width: 640, height: 480, fps: 30, fourcc: MJPG}}" \
  --teleop.type=so101_leader \
  --teleop.port=/dev/so101_leader \
  --teleop.id=my_leader_arm \
  --teleop.calibration_dir=robot_info/so_leader \
  --display_data=true
```

## Inference

Leader arm not needed. Before running: arm in folded rest pose, scene set up like training, hand on the power switch.

**Diffusion** (uses RTC, so the arm does not stop while the model is thinking)

```bash
lerobot-rollout \
  --strategy.type=base \
  --policy.path=outputs/train/so101_dp_model/best \
  --inference.type=rtc \
  --inference.rtc.execution_horizon=10 \
  --inference.rtc.max_guidance_weight=10.0 \
  --robot.type=so101_follower \
  --robot.port=/dev/so101_follower \
  --robot.id=my_follower_arm \
  --robot.calibration_dir=robot_info/so_follower \
  --robot.use_degrees=true \
  --robot.max_relative_target=10 \
  --robot.cameras="{ table: {type: opencv, index_or_path: /dev/video_table, width: 640, height: 480, fps: 30, fourcc: MJPG}, wrist: {type: opencv, index_or_path: /dev/video_wrist, width: 640, height: 480, fps: 30, fourcc: MJPG}}" \
  --task="pour blocks" \
  --duration=30
```

RTC needs the local RTC changes for diffusion in `src/lerobot/policies/diffusion/` (not in upstream lerobot).

**SmolVLA** (same command, different policy and task; the task text must be exactly this)

```bash
lerobot-rollout \
  --strategy.type=base \
  --policy.path=outputs/train/smolvla_assembled \
  --robot.type=so101_follower \
  --robot.port=/dev/so101_follower \
  --robot.id=my_follower_arm \
  --robot.calibration_dir=robot_info/so_follower \
  --robot.use_degrees=true \
  --robot.max_relative_target=10 \
  --robot.cameras="{ table: {type: opencv, index_or_path: /dev/video_table, width: 640, height: 480, fps: 30, fourcc: MJPG}, wrist: {type: opencv, index_or_path: /dev/video_wrist, width: 640, height: 480, fps: 30, fourcc: MJPG}}" \
  --task="Pick up the red cup and pour the block into the blue cup." \
  --duration=30
```

## Problems

- **Port error:** check arm power/USB, then `ls -l /dev/so101_*`
- **Camera read failed:** another program may hold it (`fuser -v /dev/video*`)
- **`/dev/video_*` missing:** camera is in a different USB port
- **Don't use `uv run`**, use the conda env
