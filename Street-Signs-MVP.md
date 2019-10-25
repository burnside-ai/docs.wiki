Define what we're going to do:

* what are major components, that we can work on
* what is the first "goal" for usability
* create some tasks to actually do this


Components:

* UI
  * result
    * minimum: return results of location, based on provided image
    * aspirational: sign quality, other stuff
  * how
    * minimum: webpage to submit a picture and receive a result
    * aspirational: native mobile app
* image parser
  * result
    * minimum: identify location of an image based on parsing the appearance of street signs
    * minimum: only accept identifiable sign images (e.g. is this a sign)
  * how
    * minimum: 
      * dataset pictures of portland street signs
      * utilize pre-trained models
      * tbd how
* image intake from user
  * result
    * minimum: store the image that is submitted
  * how
    * TBD
* image intake for model training
  * result
    * minimum: mechanism for processing images for training models
  * how
    * TBD


Parking Lot
* street identifier game: allow a user to view and identify location of a given image, to help train models
* find a way/source to identify or obtain street sign images
* analytics around score of street signs
