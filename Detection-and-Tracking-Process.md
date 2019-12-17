# Detection and Tracking Process
The detection process outlined in [Tracking Pipeline](https://github.com/ubcbraincircuits/NaturalMouseTracker/wiki/Tracking-Pipeline) is detailed here.
To localize the mice, we use a system known as You Only Look Once, developed by Joseph Redmon. Its speed and accuracy make it an ideal candidate for this application, but it does not handle everything for us. The *tracking* is up to us, and it is handled as follows.
## Tracking By Detection
YOLO, as it shall henceforth be called, is essentially a **bounding-box regressor**. We use this to obtain accurate localizations of the up to four mice within the frame, returned as a tuple of center location, width, and height. We can use this to continue tracks with a greedy approach, using Intersection Over Union as our main tracking information.

### IOU
The most reliable method of continuing tracks is to calculate the intersection of each bounding box with the previous bounding box, and divide it by the union of the two bounding boxes.

[Extending IOU Based Multi-Object Tracking by Visual Information](http://elvera.nue.tu-berlin.de/files/1547Bochinski2018.pdf)