#Overview

This use case covers the situation where a research group is designing a classification scheme for a new dataset. The concrete example used here is a set of images depicting particle **clusters** - groups of adjacent pixels recorded by the [Timepix hybrid silicon pixel detector](https://cernatschool.web.cern.ch/content/timepix-hybrid-silicon-pixel-detector) representing traces left by ionising radiation in the detector (see the image below for an example of a typical cluster).

![An example of a "branched" cluster from a Timepix detector.](http://cernatschool.web.cern.ch/sites/cernatschool.web.cern.ch/files/08.PNG)

_An example of a "branched" cluster from a Timepix detector._

A local instance of **Panoptes** is used to iteratively develop a _new_ workflow for the dataset that can then be used by Citizen Scientists to classify the subjects in the test dataset and, potentially, other datasets from the same data source.

#The use case

##Actors

* The **User**: The researcher (i.e. school student) designing the classification scheme for the dataset (there may actually be more than one person involved, but we will refer to a single "user" for simplicity).

##Platforms

* The **User** has access to a Ubuntu-based Virtual Machine running on a laptop with VirtualBox (e.g. Xubuntu 14.04). The **VM** image size is small (e.g. 20GB), and so running other virtual machines or docker instances is not possible.

##Storage

* All storage is provided by the laptop running the **VM**, either within the **VM** image itself or on a VirtualBox shared folder.

##Networking

* No local networking should be required - everything should run on the local laptop (on the **VM**). Access to the internet is available for logging in to the Zooniverse.

##Inputs

* The **test dataset**: a set of cluster images - typically O(100) images, nothing more than O(100MB) in total. This will be provided by the **User**.

##Processes

The **User** should be able to:

* Create a **subject set** from the **test dataset**;
* Create a **workflow** from scratch for classifying the **test dataset**;
* Run the **workflow** on the **test dataset** to create a **classification set**;
* View the results of running a given **workflow** for a given **dataset**;
* Delete the **classification set** for a givenb **workflow**;
* Edit the **workflow** - either creating a new one or editing a previous one.

##Outputs

* A **final workflow** ready for use in a production **Panoptes** project;
* A view of the **classification set** for the **test dataset** from the ** final workflow** - ideally via the D3 web interface (running locally).