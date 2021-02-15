Reference: <https://github.com/PX4/PX4-Devguide/issues/398>

(All of the following commands are run under `PX4-Autopilot` root folder)

- The airframe configurations already exists at `ROMFS/px4fmu_common/init.d-posix/airframes/6012_typhoon_ctrlalloc*`
- Copy over typhoon_h480 models:

```bash
cp -r Tools/sitl_gazebo/models/typhoon_h480 Tools/sitl_gazebo/models/typhoon_ctrlalloc
```

- Under `Tools/sitl_gazebo/models/typhoon_ctrlalloc`, rename all filenames that contain `typhoon_h480` to `typhoon_ctrlalloc`
- Copy over the default world for typhoon_h480:

```bash
cp Tools/sitl_gazebo/typhoon_h480.world Tools/sitl_gazebo/typhoon_ctrlalloc.world
```

- Add the new vehicle model to cmake configurations in `platforms/posix/cmake/sitl_target.cmake`:
  - line 94: `set(models none shell ... typhoon_h480 ...)`
  - change to: `set(models none shell ... typhoon_h480 typhoon_ctrlalloc ...)`
