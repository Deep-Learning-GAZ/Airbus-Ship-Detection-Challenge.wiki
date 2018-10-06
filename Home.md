# Welcome to the Airbus Ship Detection Challenge wiki!
## About CI
Tasks are collected in under the Issues tab. From the filter select _Everything assigned to you_ to see only your tasks.
Please include the issue's number in your commit message. For example: _#1 Class interface created_.
## Data structure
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