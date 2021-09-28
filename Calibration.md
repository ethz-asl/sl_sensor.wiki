# Calibration Procedure Overview

As of now, calibration is done between each camera-projector pair separately. This is sufficient for our use case where we are always using only one camera-projector pair during the scanning process. It is also accurate enough such that we can scan with the top camera and obtain rgb information by projecting the 3D point back to the image of the left image (that is in colour mode).

We also provide an additional step of using bundle adjustment (BA) to refine the calibration of the extrinsic parameters. However, this is still largely experimental and we have not verified that this leads to improved calibration accuracy.

Summary of the calibration steps:
1. Take calibration sequences where the calibration board can be seen by the primary camera and save the decoded images
2. Calibrate the primary camera intrinsics, projector intrinsics and pri_camera-projector extrinsics
3. Take calibration sequences where the calibration board can be seen by the secondary camera and save the decoded images
4. Calibrate the secondary camera intrinsics, sec_camera-projector extrinsics while fixing the projector intrinsics to those estimated in step 2
Multi-cam BA (experimental and optional)
5. Take calibration sequences where the calibration board can be seen by both primary and secondary camera. Save the decoded images
6. Using decoded images, generate a BA problem file
7. Refine calibration parameters using Multi-cam BA

In our case, the primary camera is the top camera while the secondary camera is the left camera.

# Calibration Target

We use a **grey** checkerboard calibration target (10 rows, 15 cols, 15mm grid size) that can be downloaded from [here](https://drive.google.com/file/d/1qjS9776GOQJY-vpTe8_UUROzjNnLaU5k/view?usp=sharing). This was generated using Calib.io's [Pattern Generator](https://calib.io/pages/camera-calibration-pattern-generator). The calibration board should be as flat as possible.

Note: If you decide to use a calibration target different from the one provided, change the calibration board parameters found in _core/sl_sensor/calibration/params/default_parameters.yaml_ before starting the calibration procedure.

# Calibration Sequence Acquisition GUI 

# Calibration Sequence Acquisition Dos and Don'ts

In order to achieve a good calibration of the system, pictures of the calibration target should be 1) taken at various angles 2) cover the edges and corners of both the camera and projector frame (as much as possible).

TODO: Insert image with some examples

A good calibration sequence should look like this on the Calibration Sequence Acquisition GUI:

Examples of bad calibration sequences are shown below

# Calibrate Primary Camera (Steps 1-2)

* Initialise Versavis camera stream `roslaunch versavis dual_bf_mono_sls_versavis_run_versavis.launch`
* Launch CSA GUI, save decoded images in the folder named _primary_camera_ located `roslaunch sl_sensor_calibration acquire_calibration_sequences.launch save_filename:=primary_camera` . This folder is located within within _core/sl_sensor_calibration/calibration_sessions_
* Take calibration sequences using GUI where the top camera images can detect the calibration target. Terminate GUI when you are done.
* Run calibrator on the folder were the decoded images are saved `roslaunch sl_sensor_calibration calibrate_primary_camera.launch save_filename:=primary_camera`. If successful, results will be saved in the files _primary_camera/primary_camera.xml_ and _projector/projector.xml_ in the _core/sl_sensor_calibration/calibration_files_ folder
* You can visualise the calibration results by calling `roslaunch sl_sensor_calibration view_primary_camera_calibration_residuals.launch` . A successful calibration should have a reprojection error plot similar to the one shown below (Points centered about the origin, most within a 0.5px radius of the origin)

<img src="https://user-images.githubusercontent.com/19413243/135096199-242b6f07-8227-4931-a6c9-924c3743ff3b.png" alt="drawing" width="1000"/>

Additional pointers:
* Terminal output when running calibrate_primary_camera.launch will warn you if there are large reprojection errors for a particular calibration sequence. To ignore a particular image and re-perform the calibration without it, simply append 'r' in the shading image. For example, if sequence 12 is giving problems, go to _core/sl_sensor_calibration/calibration_sessions/primary_camera/cam2/shading_ and rename 12.bmp to be r12.bmp

# Calibration Secondary Camera (Steps 3-4)

The steps to calibrate the secondary camera is similar to the one for the primary camera

* Initialise Versavis camera stream `roslaunch versavis dual_bf_mono_sls_versavis_run_versavis.launch`
* Launch CSA GUI, save decoded images in the folder named _secondary_camera_ located `roslaunch sl_sensor_calibration acquire_calibration_sequences.launch save_filename:=secondary_camera` 
* Take calibration sequences using GUI where the left camera images can detect the calibration target. Terminate GUI when you are done.
* Run calibrator on the folder were the decoded images are saved `roslaunch sl_sensor_calibration calibrate_secondary_camera.launch save_filename:=secondary_camera`. If successful, results will be saved in the file _secondary_camera/secondary_camera.xml_in the _core/sl_sensor_calibration/calibration_files_ folder
* You can visualise the calibration results by calling `roslaunch sl_sensor_calibration view_secondary_camera_calibration_residuals.launch` 

# Experimental: Extrinsic Refinement Using Bundle Adjustment (Steps 5-7)