Welcome to the Western Power "PV Image Analysis" challenge

### *** Images for this challenge are going through final review (14/9).  Check back in the next few days.  ***

# Introduction
The objective of this challenge is to define a model that can accurately predict whether a land parcel has PV (Photovoltaic) panels installed or not.  Examples of the images can be seen in the [images](https://github.com/bevancole/WP_PV_Image_Analysis/tree/master/images) folder.

While Western Power has already used a model to help identify PV systems that were not in our records, improving this model may identify more systems that were previously missed.  In addition, we have a number of business problems in the pipeline that may benefit from some image analysis. 

There are a few optional challenges that are described further below.

# Background
The Perth Machine Learning Group (PMLG) follow Jeremy Howard's free Fast.ai course (see www.fast.ai).
This challenge can use any methods to arrive at a good result, but for the Fast.ai followers, you should have some success with the challenge simply following the first lesson from Jeremy's course.  That being said, applying techniques learnt during the later lessons are likely to yield improved results.

# Images Provided
We have provided a set of images labelled as containing PV panels, and some labelled with no PV Panels, but there may still be some incorrectly labelled images.
NB: Please notify us if you find any incorrectly labelled images, and we will remove these from the dataset.

One of the challenges with image analysis can be variations in image sizes.  Image sizes do vary in this challenge, as land parcels vary in size.  In the majority of cases, the land parcel is a standard house block of between 400m2 and 1000m2, but with industrial areas, or hobby farms and farms, the land parcels can be very large.   

To assist in analysing and understanding the images provided, they have been broken into three groups:
1. **Previous Training images**:  Reasonably confident the labels are correct.  May contain some larger land parcel images
2. **Industrial sites**: These are generally large land parcels and can have large PV installations.  There may be some incorrectly labelled images.
3. **Additional training images**: An additional set of labelled data has been provided to increase the training set, but there may be some incorrectly labelled images. Generally these are urban land parcels.

The groups of images are described in the Data page. 

# Optional Challenges
1. Provide an algorithm, or approach, that can be used to identify PV systems in large land parcels.  
2. Provide an algorithm, or approach, that can be used to determine the size of the installed PV system.  For example, a house may have 24 panels, while a industrial complex might have 300 panels.  
