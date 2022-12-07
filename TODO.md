# Functionality planned

## Physical Control
- [x] toggle erasers
  - [ ] control angle of erasers being put down
- [ ] move whole contraption (motors) [limit switch]
  - [ ] forward/back
- [ ] camera on/off and idling

## Board Scanning

- [ ] taking a photo on each interval or starting video
- [ ] access photo taken from each of the cameras
  - [accessing multiple cameras with a RPi](https://pyimagesearch.com/2016/01/18/multiple-cameras-with-the-raspberry-pi-and-opencv/)
- [ ] fisheye distortion handling
- [ ] stitch based on cam position
  - [defisheye python module](https://pypi.org/project/defisheye)
  - [defisheye module documentation and examples](http://www.fmwconcepts.com/imagemagick/defisheye/index.php)
  - [correcting fisheye distortion programmatically](https://stackoverflow.com/questions/2477774/correcting-fisheye-distortion-programmatically)
- [ ] whiteboard edge detection and cropping
- [x] vertical stitching (from all cameras)
  - [image stitching with OpenCV](https://pyimagesearch.com/2018/12/17/image-stitching-with-opencv-and-python/)
  - [real-time stitching with OpenCV](https://pyimagesearch.com/2016/01/25/real-time-panorama-and-image-stitching-with-opencv/)
- [ ] horizontal stitching
  - [ ] real-time stitching
- [ ] saving the photo to storage or transmitting to somewhere

### technology/tools:
  - [OpenCV documentation](https://docs.opencv.org/4.x/index.html)
  - [Pillow (Python Imaging Library) documentation](https://pillow.readthedocs.io/en/stable/)

## GUI
To Interface everything
- [x] Simple UI to control actions
- [ ] add debug/production mode
- [ ] have button click events
- [ ] save file location
- [ ] exception reporting
- [ ] current status
  - [ ] progress bar
