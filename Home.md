# Sammie-Roto 2 Documentation

## Overview
Sammie-Roto 2 is a free and open source application which allows you to load videos or images, and then use AI models to mask and track objects within the scene. It can currently do segmentation (create binary masks where every pixel is either masked or not masked) using [Segment Anything Model 2](https://github.com/facebookresearch/sam2). It can also do matting (create soft masks with areas of partial transparency) using the [MatAnyone](https://github.com/pq-yang/MatAnyone) model. There are also several options for cleaning up masked areas and edges, and a full-featured export dialog.

## Installation (Windows)
* Download latest Windows version from [releases](https://github.com/Zarxrax/Sammie-Roto-2/releases)
* Extract the zip archive to a location that is convenient to access.
* Double-click 'install_dependencies.bat' and follow the prompt. Several gigabytes of dependencies and model files will be downloaded.
* Double-click 'run_sammie.bat' to launch the software.
* Everything is self-contained in the Sammie-Roto folder. If you want to remove the application, simply delete this folder. You can also move the folder.

## Installation (Linux or Mac)
* Ensure [Python](https://www.python.org/) is installed (version 3.10 or higher)
* Download latest Linux/Mac version from [releases](https://github.com/Zarxrax/Sammie-Roto-2/releases)
* Extract the zip archive to a location that is convenient to access.
* Open a terminal and navigate to the Sammie-Roto folder that you just extracted from the zip.
* Execute the following command: bash install_dependencies.sh then follow the prompt. Several gigabytes of dependencies and model files will be downloaded.
* MacOS users: double-click "run_sammie.command" to launch the program. 
* Linux users: bash run_sammie.command or execute the file however you prefer.

##Interface Overview


## Basic Usage
Go to the File menu and select Load Video, then you can load a short video clip. Some sample videos that you can try out are in the "examples" folder. You are expected to trim the clip down to a single scene before loading it into Sammie-Roto. The entire video clip will be converted to a series of images, so attempting to load long videos will take a long time and use up a lot of disk space.

Once a video is loaded, you should be in the Segmentation-Edit view, and the segmentation tab should be selected in the right panel. You can left-click on the image to add points indicating areas that you want to be masked. You can right-click to indicate areas that should not be included in the mask. It is recommended to use as few points as possible.

If there are multiple objects in the video that you want to select, you can use the object selection to label each object individually. You can also write a name for each object which may be helpful keeping track of the different objects when exporting.

The "track objects" button in the right panel will propagate your masks across all frames of the video, automatically tracking the objects that you selected. If the tracking goes off-course, you can go back and add masks on other frames of the video to help it stay on track. Note that adding or removing points on the video will delete any tracking data, requiring you to run tracking again.

If you are working with animation, which typically only changes on every 2 or 3 frames, you can click the "Deduplicate masks" button after tracking has completed. This will combine similar masks, reducing chatter and making the masks much more stable between frames. If you modify points or run tracking again, you also need to run deduplicate masks again.

The run tracking and deduplicate masks buttons will display a green checkmark when they have been run and everything is up to date. If you perform any actions to invalidate the data, the green checkmarks will disappear.

If you switch to the Matting tab on the right side, you can run the MatAnyone model to create soft masks around objects. This works great for things like humans or animals where hair or fur creates areas of partial transparency. MatAnyone does its own object tracking, separate from the tracking that is performed in the segmentation tab. It just requires you to use segmentation to select an object on at least 1 frame to get it started.  If you add points to multiple frames, then MatAnyone will reset its tracking from that frame forward, which can help correct issues with the tracking, but may also disturb the temporal consistency of the mask. MatAnyone is also designed to only handle a single object at a time, so if you have multiple objects, it will multiply the processing time.

