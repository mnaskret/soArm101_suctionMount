# SO-ARM101 Suction Mount

![SO-ARM101 suction mount overview](docs/images/IMG_1895.JPEG)

This repository contains the `.stl` exports, editable part files, and URDF for a suction-based end effector for the SO-ARM101 robot arm.

The setup was designed around this [AliExpress suction cup / vacuum pump product](https://pl.aliexpress.com/item/1005006885601348.html).

If you use a different suction cup, pump, or holder geometry, expect to make small mechanical changes.

## Preview

Generated assembly preview:

![SO-ARM101 suction mount overview](docs/images/setup-overview.png)

Suction tool close-up:

![SO-ARM101 suction tool detail](docs/images/suction-tool-detail.png)

These images are generated from the URDF and mesh files in this repository using `scripts/render_readme_images.py`.

## Design Note

The original gripper motor is reused to drive the suction head linkage. Instead of only acting as a jaw actuator, that servo becomes an additional rotational degree of freedom for the end effector, which helps align the suction cup to the target surface.

In the URDF, this is represented by the `gripper` joint, which now carries the moving suction assembly rather than a conventional two-finger gripper payload.

## Repository Contents

- `assets/*.stl` - printable mesh exports for the arm parts and suction-mount parts
- `assets/*.part` - editable/source part exports
- `so_arm101_sp.urdf` - URDF for the full SO-ARM101 assembly with the suction tool attached
- `scripts/render_readme_images.py` - script used to generate the preview images in this README

The URDF includes a dedicated suction tool center point as `suction_tcp_link`, which is useful for simulation, motion planning, and calibration.

## Hardware Compatibility

This design was modeled to fit the suction hardware from the linked AliExpress listing. The product page title at the time of writing identifies it as a robot-arm vacuum pump / suction cup assembly with PWM control.

Because low-cost suction hardware often varies slightly between sellers and variants, treat the linked product as the reference part. If you order a different version, check fit before printing the full set.

## Main Suction-Specific Parts

The following files are the main parts related to the suction setup:

- `assets/pumpHolder_v1.stl`
- `assets/pumpHolder2_v1.stl`
- `assets/moving_jaw_so101_v1.stl`
- `assets/suction_v1.stl`

The repository also includes the rest of the arm meshes so the full assembly can be exported and used together.
