# Panoptes Data Model

![Panoptes class diagram](https://raw.githubusercontent.com/zooniverse/Panoptes/master/doc/class_diagram/panoptes_static_structure.png)

Panoptes handles three main tasks:
* Creating and Managing Projects
* Sending subjects for classifications and receiving classifications
* Allowing users to collect subjects

Some of these tasks have more than one component for instance:
* Project Lifecycle
    - Upload Subjects
    - Create Workflows
    - Group Subjects and Associate them with workflows
    - Manage Project Site Content
* Subject Classification
    - Generates Recents and Seen Lists
    - Update Project State
* Collections
    - Convertable into Projects
    
This is further complicated by needing to facilitate collaborative management of projects and collections, so each of those resources can either have a single owner (a User) or a collective owner (a User Group). 

This document is intended to give a high-level overview of the relationships of the objects in Panoptes's data model and what tasks and subtasks they are intended to address. 

## Users
Users are the basic unit in Panoptes. They're used to determine Authorization for actions, and act as owners of Projects and Collections (although user groups can do this as well). 

Users can: 
* Own Projects
* Own Collections
* Own OAuth Application Keys
* Edit Projects they own
    - Edit their projects Workflows
    - Edit their projects Subject Sets
* Edit Collections
* Create Subjects
* View Subjects
* Classify Subjects

## Projects

