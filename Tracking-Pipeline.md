# Tracking Pipeline
The main functionality of the system is described in a sub-package known as `tracking_pipeline`.
This is broken up into four main files, which correspond to the four main steps of the pipeline.

## [Detect Mice](https://github.com/ubcbraincircuits/NaturalMouseTracker/wiki/Detection-and-Tracking-Process)
The biggest portion of the pipeline. This does most of the work in regards to segmenting and tracking the mice.
The output of the system is saved into two files: `processed.json` and `masks.json`. The `masks.json` file is not currently used, but could be implemented later for more advanced behaviour classification.

## Crop Videos
The simplest portion of the pipeline. This simply takes the output of the `processed.json` file to create videos with each mouse's bounding box isolated from the rest of the frame, for accurate pose estimation.

## Head Tail Label
This pipeline is essentially a series of bindings for the trained DeepLabCut network. The output is saved into `processed_ht.json`, as well as a video with the mice labelled and their poses described. Additionally, it approximates the head, mid, and tail vectors.

## Classify Behaviours
The conclusion of the pipeline. Using the output of the `processed_ht.json`, the behaviours of the mice are estimated and classified into a few discrete sections. These behaviours and additional information regarding them, such as the other mice involved, and the location of the specified behaviour, are saved in a local SQL database. All other mouse information, such as localization and poses, is saved as well, referenced within the SQL database.

## Automation
All of these steps are collated and collectively run with the included automation script. The automation script will parse through any folder for possible tracking folders, and process all folders as efficiently as possible with a threaded setup. The automation script is best run when you do not intend to use the computer for some time: the processing is intensive and will still take a good deal of time to process multiple days of footage.