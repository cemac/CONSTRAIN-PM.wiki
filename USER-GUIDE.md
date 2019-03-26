## USER GUIDE For Constrain PM-Tool

## About

The Constrain PM test tool is a Python flask web application interface for a SQL database hosted on Heroku at [https://constrain-test.herokuapp.com](https://constrain-test.herokuapp.com).

This the SWIFT PM tool with the swift project data and logo's removed. Some dummy data and users have been added to populate the site.

## General features:

* We have capacity to have initial data populated from csv or excel spreadsheet.
* Data is can be set to automatically be backed up daily and reformatted back to csv, excel or MS-Access. If a storage location is provided it would be possible to automatically place there for project management team to view.
* No user details such as emails are stored at the momenet (compliance with GDPR considered).
*

## Notes on current set up.

Swift have requested:
* PM team have admin access - view, edit, add everything.
* Work Package leaders can view associated tasks and deliverables but can only update over WP progress
* Partner leaders - each task and deliverable is assigned to a work package and a responsible partner. Partner leaders can update all assigned tasks and deliverables.
* Some users require read only access
* The swift project database is quite large and we have added in some additional sorting features to make the data more accessible.
* The database will not allow deletion of items that have other elements depending on them e.g. to delete a work package you must first reassign the corresponding tasks and deliverables.
* Filtering the database (**not yet implemented**) we're currently looking at methods to filter the database for users that are leaders for multiple work packages.   

## User Roles:

Users can have various different roles:

* **Admin** - an admin tab will appear (allowing admin level edits and adding user and 
* **View All** -  a view all tab will appear (Read only access to Work Packages, Tasks and Deliverables)
* **WP Leader** -  a WP-Leader tab will appear - Allowing access to all assigned work packages and a display view of related tasks and deliverables (to allow Work Package leaders to view progress updates)
* **Partner Leader** - A Parnter dropdown menu will appear - Allowing access to all assigned editable tasks and deliverables 

## Admin

1. Login
2. Use the admin drop down on the right to add new users, work packages, partnes, deliverable.
3. V

## General Users

