Table of Contents
=====
1. [Introduction]()
   1. [Version Control]()
   2. [Overview]()
   3. [Scope]()
   4. [Terminology]()
2. [Feature To Be Tested]()
   1. [Graphical User Interface]()
   1. [Admin Mode]()
   1. [User Mode]()
3. [Item Pass/Fail Criteria]()
   1. [Exit Criteria]()
4. [References]()
5. [Test Design Specification]()
   1. [Graphical User Interface]()
       1. [Sub features to be tested]()
       1. [Test Cases]()
   1. [Admin Mode]()
       1. [Sub features to be tested]()
       1. [Test Cases]()
   1. [User Mode]()
       1. [Sub features to be tested]()
       1. [Test Cases]()
6. [Detailed Test Cases]()
***
# 1. Introduction
## 1. Version Control
## 2. Overview 
We have two modes in our system which is admin mode and user mode. These modes and all interfaces that before mentioned in SRS and SDD Document will be tested. 
## 3. Scope
This document provides a brief explanation about what will be our test cases and when we are testing and how testing our system. 
## 4. Terminology

# 1. Features to be tested
This section lists and gives a brief description of all the major features to be tested.  For each major feature there will be a Test Design Specification added at the end of this document. 
## 1. Graphical User Interface
Basically contains, all buttons, loading and viewing content place that features will make it easier for people to use the application. 
## 2. Admin Mode
Basically contains, test and train buttons, list of contents and their views and can editable its information places. 
## 3. User Mode
Basically contains, loading content and its information add buttons. Also contains emotion result a panel. 

# 3. Item Pass/Fail Criteria
## 3.1 Exit Criteria
* 100% of the test cases are executed 
* 95% of the test cases passed 
* All High and Medium Priority test cases passed 

# 4. References
[1] CENG408_Group17_SRS_V1.0, December 12, 2020 

[2] CENG408_Group17_SDD_V1.0, December 13, 2020 

# 5. Test Design Specification
## Graphical User Interface
### Sub Features to be tested
* **Sign Up Button (GUI.SG):** 
All users (include admin) have to sign up to the system. After selecting “Sign Up” button, sign up interface will be shown.
* **Login Button (GUI.LG):**
All users (include admin) have to login to the system Selecting "Login" button, login interface will be shown.

## Test Cases
Here list all the related test cases for this feature;

## Admin Mode
### Sub features to be tested
* **Upload Content Button (AD.CNT.BT):**
After uploading the content to the content loading area in the main interface, all users (include admin) must click the "Upload" button. 
* **Get Emotion Visual Button (AD.EV.BT):**
Admin who wants to learn the emotional state of the uploaded content (only video, not audio) has to click on the "Get Result Visual" button. 
* **Get Emotion Fusion Button (AD.EF.BT):**
Admin who wants to learn the emotional state of the uploaded content (video with audio) has to click on the "Get Result Fusion" button. 
* **Get Emotion Audio Button (AD.EA.BT):**
Admin who wants to learn the emotional state of the uploaded content (only audio) has to click on the "Get Result Audio" button. 
* **List All Content Button (AD.LST.BT):**
The admin who wants to see the content he has uploaded should click the "List All Contents" button. Admin can see all of their contents after listing all the contents. 
* **Show Content Button (AD.SHW.BT):**
Admin can see the information of the content. 
* **Add Content Information Button (AD.ADD.BT):**
Admin can add the information of the content.
* **Edit Content Information Button (AD.EDT.BT):**
Admin can edit the information of the content. 
* **Delete Content Information Button (AD.DEL.BT):**
Admin can delete the information of the content.
* **List All User Button (AD.LSTUS.BT):** 
The admin who wants to see the all users in the system, should click the "List All Users" button. Admin can see all of their information after listing all the users. 
* **Show Users Button (AD.SHWUS.BT):** 
Admin can see the information of the user.
* **Add User Information Button (AD.ADDUS.BT):**
Admin can add the information of the user. 
* **Edit User Information Button (AD.EDTUS.BT):**
Admin can edit the information of the user.
* **Delete User Information Button (AD.DELUS.BT):**
Admin can delete the information of the user. 
* **System Train Button (AD.SYSTR.BT):**
Admin can train the system at any time.
* **System Analyze Button (AD.ANLZ.BT):**
Admin can analyze the system at any time. 

## Test Cases
Here list all the related test cases for this feature;

## User Mode
### Sub features to be tested
* **Upload Content Button (U.CNT.BT):**
After uploading the content to the content loading area in the main interface, all users (include admin) must click the "Upload" button. 
* **Get Emotion Button (U.E.BT):**
All users (include admin) who wants to analyze the emotional state of the uploaded content has to click on the "Get Result" button.
* **List All Content Button (U.LST.BT):**
The admin who wants to see the content he has uploaded should click the "List All Contents" button. Admin can see all of their contents after listing all the contents.
* **Show Content Button (U.SHW.BT):**
Admin can see the information of the content. 
* **Add Content Information Button (U.ADD.BT):**
Admin can add the information of the content. 

## Test Cases
Here list all the related test cases for this feature;

# Detailed Test Cases













