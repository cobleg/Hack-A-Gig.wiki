# Introduction
This section provides a list of tasks to deliver a predictive algorithms that accurately forecast:
* whether a land parcel has a PV system installed
* the size of an identified PV system

# Task list
## Download data
* Download the images from : https://XXXXXXX
* Develop a model using open source libraries (e.g. Python/Anaconda)

## Explore the data: "PV" vs "Not PV" 
Explore the images provided in both the "PV" and "Not_PV" folders to gain an understanding of the variation that exists in the images.  You will see that the images vary considerably in size and style of land parcel, ranging from residential through to industrial (larger) and finally to large land parcels (e.g. farms and schools) where the PV system might only be visible in a small portion of the image.

Include in the data download is approximately 6000 images with "PV" systems installed, and 9000 images with "No PV" system installed. While the data labels have been heavily scrutinised, there is a higher confidence in the labels on the lower numbered images. These include:
* PV images in the range 000001 --> 019999 (~1600 images)
* Not PV images in the range 100001 --> 119999 (~2000 images)

Images in the following ranges have reviewed, but not to the same degree, so there may be incorrectly labelled images in these sets:
* PV images above 020000 --> (~8000 images)
* Not PV images above 120000 --> (~4000 images)

NB:  If you do identify incorrectly labelled data, please provide a list to the organisers, so the errors can be corrected. 

## Explore the data: PV sizing
All the PV images have been named with metadata included to assist with part B of this challenge.  For example, one image name in "000012 3500 20 09062011_cropped.jpg", and this describes the contents of the images as follows:
* 000012 : Image 12 in the set (every image has a unique number).
* 3500 : This is the size of the installed PV system (watts), as defined in Western Power's systems (3500w = 3.5kW system).
* 20 :  This is the estimated number of panels installed on the land parcel.  It is important to understand that PV panels have become more efficient over time, so the estimate of panels is based on the installed size (3500), divided by the estimated generation capacity of each panel.  For the purposes of this estimate, the generation capacities used range from 200w (2010 installed) through to 280w (installed 2018).
* 09062011 : This is the date that the PV system was installed, as defined in Western Power's systems (09062011 = 9th of June 2011).



## Prepare the Data
To avoid developing a model that over fits on the training data, we recommend that you split the data into a training and validation set, as described in fast.ai.
## Develop candidate models
* Develop models 
Create a list of candidate predictive algorithms
* Apply algorithms in test harness.
## Assess performance
* Select and define the appropriate loss functions
## Make a recommendation
* Write a short summary outlining the reasons for recommending a particular algorithm in terms of: ease of application; accuracy; ability to audit the model; reliability; and degree of insight the model generates.


* Post the code on Github and provide a link to Bevan Cole and Grant Cobel-Neal 


