To take into account projector lens distortion, we pre-distort the patterns before uploading them onto the Lightcrafter 4500.

1. Generate the new patterns using the new projector.xml generated during the calibration procedure. Generated patterns can be found in the _core/sl_sensor_codec/patterns_ folder \
`roslaunch sl_sensor_codec genertate_patterns.launch`
2. Launch the [Lightcrafter 4500 GUI](https://github.com/ethz-asl/lightcrafter_4500_gui) and create a new firmware .bin file as shown in the image below.

![upload_pattern](https://user-images.githubusercontent.com/19413243/135110959-a24de36e-aea2-4098-a880-606abf537551.png)

Make sure names of the .bmp images correspond to the correct image indices

3. Upload the new firmware onto the projector as documented [here](https://github.com/ethz-asl/sl_sensor/wiki/Initial-Software-Setup)