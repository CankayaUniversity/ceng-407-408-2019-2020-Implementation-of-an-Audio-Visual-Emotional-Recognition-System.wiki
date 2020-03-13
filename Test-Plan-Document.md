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
| Acronym | Definition |
|:----:|----------|
|   GUI   |Graphical User Interface|
|   AM    | Admin Mode |
| UM | User Mode|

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
| TC ID | Requirements | Priority | Scenario Description |
|:----:|----------|----------|----------|
|GUI.SG|   |High| Select Sign Up button. After selection registered in system.|
|GUI.LG|   |High| Select log in button. After selection log in to the system.|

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
* **Show Users Information Button (AD.SHWUS.BT):** 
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
| TC ID | Requirements | Priority | Scenario Description |
|:----:|----------|----------|----------|
|AD.CNT.BT|   |High| Select Upload Content button. After selection uploaded content in system.|
|AD.EV.BT|   |High| Select Get Emotion Visual button. After selection, system give the emotion state according to visual algortihm.|
|AD.EF.BT|   |High| Select Get Emotion Fusion button. After selection, system give the emotion state according to fusion algorithm.|
|AD.EA.BT|   |High| Select Get Emotion Audio button. After, system give the emotion state according to audio algorithm.|
|AD.LST.BT|   |High| Select List all content button. After selection, all contents list in screen.|
|AD.SHW.BT|   |High| Select Show content button. After selection, content' content shows in screen. |
|AD.ADD.BT|   |High| Select Add Content Information button. After selection, content information add in the system.|
|AD.EDT.BT|   |High| Select Edit Content Information button. After selection, content information edit in the system.|
|AD.DEL.BT|   |High| Select Delete Content Information button. After selection, content information delete in the system.|
|AD.LSTUS.BT|   |High| Select List all user button. After selection, all users list in screen.|
|AD.SHWUS.BT|   |High| Select Show users Information button.After selection, user informations show in the system.|
|AD.ADDUS.BT|   |High| Select Add User Information button. After selection, user information add in the system.|
|AD.EDTUS.BT|   |High| Select Edit User Information button. After selection, user information edit in the system.|
|AD.DELUS.BT|   |High| Select Delete User Information button. After selection, user information delete in the system.|
|AD.SYSTR.BT|   |High| Select System Train button. After selection, System train start with new data.|
|AD.ANLZ.BT|   |High| Select System Analysis button. After selection, system analsis shows in the screen from using users information.|

## User Mode
### Sub features to be tested
* **Upload Content Button (U.CNT.BT):**
After uploading the content to the content loading area in the main interface, all users (include admin) must click the "Upload" button. 
* **Get Emotion Visual Button (U.EV.BT):**
The user who wants to learn the emotional state of the uploaded content (only video, not audio) has to click on the "Get Result Visual" button. 
* **Get Emotion Fusion Button (U.EF.BT):**
The user who wants to learn the emotional state of the uploaded content (video with audio) has to click on the "Get Result Fusion" button. 
* **Get Emotion Audio Button (U.EA.BT):**
The user who wants to learn the emotional state of the uploaded content (only audio) has to click on the "Get Result Audio" button. 
* **List All Content Button (U.LST.BT):**
The user who wants to see the content he has uploaded should click the "List All Contents" button. Admin can see all of their contents after listing all the contents.
* **Show Content Button (U.SHW.BT):**
The user can see the information of the content. 
* **Add Content Information Button (U.ADD.BT):**
The user can add the information of the content. 

## Test Cases
Here list all the related test cases for this feature;
| TC ID | Requirements | Priority | Scenario Description |
|:----:|----------|----------|----------|
|U.CNT.BT|   |High| Select Upload Content button. After selection uploaded content in system.|
|U.EV.BT|   |High| Select Get Emotion Visual button. After selection, system give the emotion state according to visual algortihm.|
|U.EF.BT|   |High| Select Get Emotion Fusion button. After selection, system give the emotion state according to fusion algorithm.|
|U.EA.BT|   |High| Select Get Emotion Audio button. After, system give the emotion state according to audio algorithm.|
|U.LST.BT|   |High| Select List all content button. After selection, all contents list in screen.|
|U.SHW.BT|   |High| Select Show content button. After selection, content' content shows in screen. |
|U.ADD.BT|   |High| Select Add Content Information button. After selection, content information add in the system.|

# 6. Detailed Test Cases
## 6.1 GUI.SG
| TC ID | GUI.SG |
|:-:|--|
|Purpose||
|Requirements||
|Priority||
|Estimated Time Needed||
|Dependency||
|Setup||
|Procedure||
|Cleanup||
## 6.2 GUI.LG
| TC ID | GUI.LG |
|:-:|--|
|Purpose||
|Requirements||
|Priority||
|Estimated Time Needed||
|Dependency||
|Setup||
|Procedure||
|Cleanup||
## 6.3  AD.CNT.BT
| TC ID | AD.CNT.BT |
|:-:|--|
|Purpose||
|Requirements||
|Priority||
|Estimated Time Needed||
|Dependency||
|Setup||
|Procedure||
|Cleanup||
## 6.4 AD.EV.BT
| TC ID | AD.EV.BT |
|:-:|--|
|Purpose||
|Requirements||
|Priority||
|Estimated Time Needed||
|Dependency||
|Setup||
|Procedure||
|Cleanup||
## 6.4 AD.EF.BT
| TC ID | AD.EF.BT |
|:-:|--|
|Purpose||
|Requirements||
|Priority||
|Estimated Time Needed||
|Dependency||
|Setup||
|Procedure||
|Cleanup||
## 6.5 AD.EA.BT 
| TC ID | AD.EA.BT|
|:-:|--|
|Purpose||
|Requirements||
|Priority||
|Estimated Time Needed||
|Dependency||
|Setup||
|Procedure||
|Cleanup||
## 6.6 AD.LST.BT
| TC ID | AD.LST.BT |
|:-:|--|
|Purpose||
|Requirements||
|Priority||
|Estimated Time Needed||
|Dependency||
|Setup||
|Procedure||
|Cleanup||
## 6.7 AD.SHW.BT
| TC ID | AD.SHW.BT|
|:-:|--|
|Purpose||
|Requirements||
|Priority||
|Estimated Time Needed||
|Dependency||
|Setup||
|Procedure||
|Cleanup||
## 6.8 AD.ADD.BT
| TC ID | AD.ADD.BT |
|:-:|--|
|Purpose||
|Requirements||
|Priority||
|Estimated Time Needed||
|Dependency||
|Setup||
|Procedure||
|Cleanup||
## 6.9 AD.EDT.BT
| TC ID | AD.EDT.BT |
|:-:|--|
|Purpose||
|Requirements||
|Priority||
|Estimated Time Needed||
|Dependency||
|Setup||
|Procedure||
|Cleanup||
## 6.10 AD.DEL.BT
| TC ID | AD.DEL.BT|
|:-:|--|
|Purpose||
|Requirements||
|Priority||
|Estimated Time Needed||
|Dependency||
|Setup||
|Procedure||
|Cleanup||
## 6.11 AD.LSTUS.BT
| TC ID | AD.LSTUS.BT |
|:-:|--|
|Purpose||
|Requirements||
|Priority||
|Estimated Time Needed||
|Dependency||
|Setup||
|Procedure||
|Cleanup||
## 6.12 AD.SHWUS.BT
| TC ID | AD.SHWUS.BT |
|:-:|--|
|Purpose||
|Requirements||
|Priority||
|Estimated Time Needed||
|Dependency||
|Setup||
|Procedure||
|Cleanup||
## 6.13 AD.ADDUS.BT
| TC ID | AD.ADDUS.BT |
|:-:|--|
|Purpose||
|Requirements||
|Priority||
|Estimated Time Needed||
|Dependency||
|Setup||
|Procedure||
|Cleanup||
## 6.14 AD.EDTUS.BT
| TC ID | AD.EDTUS.BT |
|:-:|--|
|Purpose||
|Requirements||
|Priority||
|Estimated Time Needed||
|Dependency||
|Setup||
|Procedure||
|Cleanup||
## 6.15 AD.DELUS.BT
| TC ID | AD.DELUS.BT |
|:-:|--|
|Purpose||
|Requirements||
|Priority||
|Estimated Time Needed||
|Dependency||
|Setup||
|Procedure||
|Cleanup||
## 6.16 AD.SYSTR.BT
| TC ID | AD.SYSTR.BT |
|:-:|--|
|Purpose||
|Requirements||
|Priority||
|Estimated Time Needed||
|Dependency||
|Setup||
|Procedure||
|Cleanup||
## 6.17 AD.ANLZ.BT
| TC ID | AD.ANLZ.BT |
|:-:|--|
|Purpose||
|Requirements||
|Priority||
|Estimated Time Needed||
|Dependency||
|Setup||
|Procedure||
|Cleanup||
## 6.18 U.CNT.BT
| TC ID | U.CNT.BT |
|:-:|--|
|Purpose||
|Requirements||
|Priority||
|Estimated Time Needed||
|Dependency||
|Setup||
|Procedure||
|Cleanup||
## 6.19 U.EV.BT
| TC ID | U.EV.BT |
|:-:|--|
|Purpose||
|Requirements||
|Priority||
|Estimated Time Needed||
|Dependency||
|Setup||
|Procedure||
|Cleanup||
## 6.20 U.EF.BT
| TC ID | U.EF.BT |
|:-:|--|
|Purpose||
|Requirements||
|Priority||
|Estimated Time Needed||
|Dependency||
|Setup||
|Procedure||
|Cleanup||
## 6.21 U.EA.BT
| TC ID | U.EA.BT |
|:-:|--|
|Purpose||
|Requirements||
|Priority||
|Estimated Time Needed||
|Dependency||
|Setup||
|Procedure||
|Cleanup||
## 6.22 U.LST.BT
| TC ID | U.LST.BT |
|:-:|--|
|Purpose||
|Requirements||
|Priority||
|Estimated Time Needed||
|Dependency||
|Setup||
|Procedure||
|Cleanup||
## 6.23 U.SHW.BT
| TC ID | U.SHW.BT |
|:-:|--|
|Purpose||
|Requirements||
|Priority||
|Estimated Time Needed||
|Dependency||
|Setup||
|Procedure||
|Cleanup||
## 6.24 U.ADD.BT
| TC ID | U.ADD.BT |
|:-:|--|
|Purpose||
|Requirements||
|Priority||
|Estimated Time Needed||
|Dependency||
|Setup||
|Procedure||
|Cleanup||










