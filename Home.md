# Welcome to the Airbus Ship Detection Challenge wiki!
## About the project
Our project aims to create a neural network to detect ships on a satellite image. This task is important to track traffic and increase security against pirates.

There are many solutions for object detection on image, but they were not yet implemented on satellite images to detect ships. Previous solutions use classic computer vision techniques.
## Data structure
The Data can be downloaded from this [Kaggle competition](https://www.kaggle.com/c/airbus-ship-detection/data). Than the data should be unzip and ordered as described bellow.

The data is not uploaded to the version control system, it should be downloaded separately. From the root of the project the structure look as following:
* data
  * train
    * 000a4d4fd.jpg
    * ...
  * test
    * 000aed819.jpg
    * ...
  * train_ship_segmentations.csv
  * test_ship_segmentations.csv