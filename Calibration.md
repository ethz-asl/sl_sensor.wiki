# Calibration Procedure Overview

As of now, calibration is done between each camera-projector pair separately. This is sufficient for our use case where we are always using only one camera-projector pair during the scanning process. It is also accurate enough such that we can scan with the top camera and obtain rgb information by projecting the 3D point back to the image of the left image (that is in colour mode).

We also provide an additional step of using bundle adjustment (BA) to refine the calibration of the extrinsic parameters. However, this is still largely experimental and we have not verified that this leads to improved calibration accuracy.

Summary of the calibration steps:
1. Take calibration sequences where the calibration board can be seen by the primary camera and save the decoded images
2. Calibrate the primary camera intrinsics, projector intrinsics and pri_camera-projector extrinsics
3. Take calibration sequences where the calibration board can be seen by the secondary camera and save the decoded images
4. Calibrate the secondary camera intrinsics, sec_camera-projector extrinsics while fixing the projector intrinsics to those estimated in step 2
Multi-cam BA (Experimental and optional)
5. Take calibration sequences where the calibration board can be seen by both primary and secondary camera. Save the decoded images
6. Using decoded images, generate a BA problem file
7. Refine calibration parameters using Multi-cam BA

In our case, the primary camera is the top camera while the secondary camera is the left camera.

# Calibration Target

We use a **grey** checkerboard calibration target (10 rows, 15 cols, 15mm grid size) that can be downloaded from [here](https://drive.google.com/file/d/1qjS9776GOQJY-vpTe8_UUROzjNnLaU5k/view?usp=sharing). This was generated using Calib.io's [Pattern Generator](https://calib.io/pages/camera-calibration-pattern-generator). The calibration board should be as flat as possible.

Note: If you decide to use a calibration target different from the one provided, change the calibration board parameters found in _core/sl_sensor/calibration/params/default_parameters.yaml_ before starting the calibration procedure.

# Calibration Sequence Acquisition GUI 

# Calibration Sequence Acquisition Dos and Don'ts

# Calibrate Primary Camera (Steps 1-2)

# Calibration Secondary Camera (Steps 3-4)

# Experimental: Extrinsic Refinement Using Bundle Adjustment (Steps 5-7)