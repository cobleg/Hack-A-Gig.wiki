# Introduction
This section provides a list of tasks to deliver a predictive algorithms that accurately forecast:
* Part A: Whether a land parcel has a PV system installed
* Part B: The size of an identified PV system

# Task list
## Download data
* Download the images from OneDrive : [PV Challenge Images](https://1drv.ms/f/s!Aj9WsNLkQqAfgT6CpYob0wLyjQN7) (link expires 1/1/2019)
* This will include 2 files (PV_release_clean_v1.zip and PV_release_extra_v1.zip)

## ****** Updated Image List 21/10/2018 ******
* As a result of feedback from participants we have removed a number of images that were falsely labelled (9 from the clean Not_PV group, 35 from the extra Not_PV group, and 1 from the extra PV group)
* We have published version 2 of the data (PV_release_clean_v2.zip and PV_release_extra_v2.zip) in OneDrive : [PV Challenge Images V2](https://1drv.ms/f/s!Aj9WsNLkQqAfgT6CpYob0wLyjQN7) 
* We have also provided 3 shell scripts that can be used to delete the falsely labelled images.  You may want to use these instead of re-extracting the images from the zip files



## Explore the data 
Included in the data download (two zip files) is approximately 9,950 images with "PV" systems installed, and 6,566 images with "No PV" system installed.  Each zip file has images in two folders ("PV" and "Not_PV")

Files in the two folders are named slightly differently, with the first part of each file name providing a unique image number (e.g. 000001 and 100001 as shown below).  All the "PV" images are less than 100,000, and all the "Not_PV" images are greater than 100,000. 

Example file names include:
* PV files names -> "000001     5000       28   17012011_cropped.jpg"  (described in more detail below)
* Not_PV file names -> "100001_cropped.jpg"

All the "PV" images have been named with metadata included to assist with part B of this challenge.  For example, one image name in "000012 3500 20 09062011_cropped.jpg", and this describes the contents of the images as follows:
* 000012 : Image 12 in the set (every image has a unique number).
* 3500 : This is the size of the installed PV system (Watts), as defined in Western Power's systems (3500w = 3.5kW system).
* 20 :  This is the estimated number of panels installed on the land parcel.  It is important to understand that PV panels have become more efficient over time, so the estimate of panels is based on the installed size (e.g. 3500), divided by the estimated generation capacity of each panel.  For the purposes of this estimate, the generation capacities used range from 160W (installed before 2011) through to 320W (installed in 2018), using a performance increment of 20W per year.  We have also rounded the calculated panel count to the nearest 2, as systems are generally installed with an even number of panels.
* 09062011 : This is the date that the PV system was installed, as defined in Western Power's systems (09062011 = 9th of June 2011).
* cropped : Indicates that the image outside the selected land parcel has been masked out (white).  
* Some image names are also suffixed with "Large": This is generally an indication of the image dimensions (i.e. high pixels count for large land parcels).

All the "Not_PV" images have a much simpler label ("100001_cropped.jpg"):
* 100001 : Image 100001 in the set (every image has a unique number), or image 1 in the Not_PV set.
* cropped : Indicates that the image outside the selected land parcel has been masked out (white).  
* Some image names are also suffixed with "Large": This is generally an indication of the image dimensions (i.e. high pixels count for large land parcels).

### PV_release_clean_v1.zip: 
This file contains the most accurate set of labels for "PV" and "Not_PV".  The following set includes mainly residential land parcels:
* PV images in the range 000001 --> 010,000 (1,636 images)
* Not PV images in the range 100,001 --> 110,000 (1,992 images)

while the following set of images are examples of larger commercial industrial PV system installations (generally >6kW):
* PV images in the range 010,001 --> 019,999 (156 images)
* Not PV images in the range 110,001 --> 119,999 (121 images)


NB:  The number of samples is in this last set is limited in part because large systems are not as common. 

### PV_release_extra_v1.zip: 
This file contains a larger set of images to assist with training and testing of models.  Images in this zip file have been reviewed, but not to the same degree, so there may be incorrectly labelled images in this set:
* PV images above 020,000 --> (8,158 images)
* Not PV images above 120,000 --> (4,453 images)


NB:  If you do identify incorrectly labelled data, please provide a list to the organisers, so the errors can be corrected.  Contributions to cleaning the data will also be recognised.


## Part A - Explore the data: "PV" vs "Not PV"  
Explore the images provided in both the "PV" and "Not_PV" folders to gain an understanding of the variation that exists in the images.  You will see that the images vary considerably in size and style of land parcel, ranging from residential through to industrial (larger) and finally to large land parcels (e.g. farms and schools) where the PV system might only be visible in a small portion of the image.

While the images have been extracted based on the parcel boundaries, there may be cases where there appears to be multiple dwellings on the one land parcel.  This can occur with strata titles, for example.


## Part B - Explore the data: PV sizing
All the PV images have been named with metadata included to assist with part B of this challenge as described above.  The panel count is the most important information for this challenge.

While it would be nice to have a model that predicts the kW system size based on panel age, for example, we do not envisage that this will be achieved.    

NB:  Western Power has not been able to assess the accuracy of this labeling approach, but from a sample review, the information is generally in the right order of magnitude. 

## Prepare the Data
To avoid developing a model that over fits on the training data, we recommend that you split the data into a training and validation set, as described in fast.ai.
## Develop candidate models
* Develop and train models to predict one or both of these challenges.
* Create a test harness to score the model against the hold out sample.
## Assess performance
* We expect the PV identification (part A) will achieve results in the high 90% accuracy of prediction on a hold out sample. To assist in understanding how the model is progressing, we encourage participants to register their progressive results in the informal public leader board spreadsheet (See the Part A sheet in the [public leader board](https://westernpowerwa-my.sharepoint.com/:x:/g/personal/grant_cobleneal_westernpower_com_au/EZbkgZEcpMVJixsOH8UXbrIBdW9q2phtKOUhKYURhvUTGg?e=oFa118)).   This should include team name, hold-out sample size and prediction accuracy on the hold-out sample.
* The PV sizing accuracy (Part B) is less well defined, and we encourage creative approaches to presenting solutions to this problem, ranging from models (ideal), but might also include an overview of the proposed approach.  If you are able to develop a model, we recommend using Root Mean Squared Error (RMSE) on the panel count to assess accuracy.  Again, results can be posted on the informal public leader board (See the Part B sheet in the [public leader board](https://westernpowerwa-my.sharepoint.com/:x:/g/personal/grant_cobleneal_westernpower_com_au/EZbkgZEcpMVJixsOH8UXbrIBdW9q2phtKOUhKYURhvUTGg?e=oFa118)). 


## Submit your model
Submissions should include the following:
* An overview of the approach used and components of your solution.
* Weights file for trained models.
* Source code used to train the model, including instructions to allow Western Power to re-run the training if required.
* Source code for scoring/assessing the model on test data withheld by Western Power (i.e. not publicly released).  This prediction accuracy will provide the final score for your submission.
* Provide access for Bevan Cole and Grant Coble-Neal.

# Awarding prizes
The following elements will be considered in awarding prizes for Challenge 2:
* Model prediction accuracy on the Western Power hold out data
* More points will be awarded for completing Part B (PV sizing)
* The information provided in support of your model:  What you tried that failed.  What techniques worked best, etc.
