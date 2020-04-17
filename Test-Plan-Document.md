Table of Contents
=====
1. [Introduction](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/Test-Plan-Document#1-introduction)
   1. [Version Control](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/Test-Plan-Document#1-version-control)
   2. [Overview](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/Test-Plan-Document#2-overview)
   3. [Scope](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/Test-Plan-Document#3-scope)
   4. [Terminology](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/Test-Plan-Document#4-terminology)
2. [Feature To Be Tested](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/Test-Plan-Document#2-features-to-be-tested)
   1. [Graphical User Interface](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/Test-Plan-Document#1-graphical-user-interface)
   1. [Admin Mode](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/Test-Plan-Document#2-admin-mode)
   1. [User Mode](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/Test-Plan-Document#3-user-mode)
3. [Item Pass/Fail Criteria](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/Test-Plan-Document#3-item-passfail-criteria)
   1. [Exit Criteria](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/Test-Plan-Document#31-exit-criteria)
4. [References](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/Test-Plan-Document#4-references)
5. [Test Design Specification](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/Test-Plan-Document#5-test-design-specification)
6. [Detailed Test Cases](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/Test-Plan-Document#6-detailed-test-cases)
***
# 1. Introduction
## 1. Version Control
| Version No| Description of Changes | Date |
|:----:|----------|-----------|
|   1.0  |First Version|February 3, 2020 |
|   1.1    | Second Version | March 10, 2020    |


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

# 2. Features to be tested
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
| TC ID | Priority | Scenario Description |
|:----:|:----------:|----------|
|GUI.SG| High| Select Sign Up button. After selection registered in system.|
|GUI.LG| High| Select log in button. After selection log in to the system.|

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
|:----:|:----------:|----------|----------|
|AD.CNT.BT| 6.1-6.2  |High| Select Upload Content button. After selection uploaded content in system.|
|AD.EV.BT| 6.1-6.2  |High| Select Get Emotion Visual button. After selection, system give the emotion state according to visual algortihm.|
|AD.EF.BT| 6.1-6.2  |High| Select Get Emotion Fusion button. After selection, system give the emotion state according to fusion algorithm.|
|AD.EA.BT| 6.1-6.2  |High| Select Get Emotion Audio button. After, system give the emotion state according to audio algorithm.|
|AD.LST.BT| 6.1-6.2  |High| Select List all content button. After selection, all contents list in screen.|
|AD.SHW.BT| 6.1-6.2  |High| Select Show content button. After selection, content' content shows in screen. |
|AD.ADD.BT| 6.1-6.2  |High| Select Add Content Information button. After selection, content information add in the system.|
|AD.EDT.BT| 6.1-6.2  |High| Select Edit Content Information button. After selection, content information edit in the system.|
|AD.DEL.BT| 6.1-6.2  |High| Select Delete Content Information button. After selection, content information delete in the system.|
|AD.LSTUS.BT| 6.1-6.2  |High| Select List all user button. After selection, all users list in screen.|
|AD.SHWUS.BT| 6.1-6.2  |High| Select Show users Information button.After selection, user informations show in the system.|
|AD.ADDUS.BT| 6.1-6.2  |High| Select Add User Information button. After selection, user information add in the system.|
|AD.EDTUS.BT| 6.1-6.2  |High| Select Edit User Information button. After selection, user information edit in the system.|
|AD.DELUS.BT| 6.1-6.2  |High| Select Delete User Information button. After selection, user information delete in the system.|
|AD.SYSTR.BT| 6.1-6.2  |High| Select System Train button. After selection, System train start with new data.|
|AD.ANLZ.BT| 6.1-6.2  |High| Select System Analysis button. After selection, system analsis shows in the screen from using users information.|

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
|:----:|:----------:|----------|----------|
|U.CNT.BT| 6.1-6.2  |High| Select Upload Content button. After selection uploaded content in system.|
|U.EV.BT| 6.1-6.2   |High| Select Get Emotion Visual button. After selection, system give the emotion state according to visual algortihm.|
|U.EF.BT| 6.1-6.2  |High| Select Get Emotion Fusion button. After selection, system give the emotion state according to fusion algorithm.|
|U.EA.BT| 6.1-6.2  |High| Select Get Emotion Audio button. After, system give the emotion state according to audio algorithm.|
|U.LST.BT| 6.1-6.2  |High| Select List all content button. After selection, all contents list in screen.|
|U.SHW.BT| 6.1-6.2  |High| Select Show content button. After selection, content' content shows in screen. |
|U.ADD.BT| 6.1-6.2  |High| Select Add Content Information button. After selection, content information add in the system.|

# 6. Detailed Test Cases
## 6.1 GUI.SG
| TC ID | GUI.SG |
|:-:|--|
|Purpose|Register to the system.|
|Requirements|-|
|Priority|H|
|Estimated Time Needed|2 min|
|Dependency|Run the application|
|Setup| Sign in to the system.|
|Cleanup|Close page|
## 6.2 GUI.LG
| TC ID | GUI.LG |
|:-:|--|
|Purpose|Sign in to the system|
|Requirements|6.1|
|Priority|H|
|Estimated Time Needed|2 min|
|Dependency|User or admin should registered in the system.|
|Setup| Sign in to system.|
|Cleanup|Close page|
## 6.3  AD.CNT.BT
| TC ID | AD.CNT.BT |
|:-:|--|
|Purpose|Adding new content|
|Requirements|6.1-6.2|
|Priority|H|
|Estimated Time Needed|2 min|
|Dependency|Admin should sign in the system.|
|Setup|Uploaded content|
|Cleanup|Close page|
## 6.5 AD.EV.BT
| TC ID | AD.EV.BT |
|:-:|--|
|Purpose|Estimate to emotion for visual data|
|Requirements|6.1-6.2|
|Priority|M|
|Estimated Time Needed|5 min|
|Dependency|Admin should sign in the system.|
|Setup|Estimated emotion for visual data|
|Cleanup|Close Page|
## 6.6 AD.EF.BT
| TC ID | AD.EF.BT |
|:-:|--|
|Purpose|Estimate to emotion for fusion data|
|Requirements|6.1-6.2|
|Priority|M|
|Estimated Time Needed|5 min|
|Dependency|Admin should sign in the system.|
|Setup|Estimated emotion for fusion data|
|Cleanup|Close Page|
## 6.7 AD.EA.BT 
| TC ID | AD.EA.BT|
|:-:|--|
|Purpose|Estimate to emotion for audio data|
|Requirements|6.1-6.2|
|Priority|M|
|Estimated Time Needed|5 min|
|Dependency|Admin should sign in the system.|
|Setup|Estimated emotion for audio data|
|Cleanup|Close Page|
## 6.8 AD.LST.BT
| TC ID | AD.LST.BT |
|:-:|--|
|Purpose|List all contents|
|Requirements|6.1-6.2|
|Priority|L|
|Estimated Time Needed|2 min|
|Dependency|Admin should sign in the system.|
|Setup|Listed all contents|
|Cleanup|Close page|
## 6.9 AD.SHW.BT
| TC ID | AD.SHW.BT|
|:-:|--|
|Purpose|Showing content' content|
|Requirements|6.1-6.2|
|Priority|M|
|Estimated Time Needed|2 min|
|Dependency|Admin should sign in the system.|
|Setup| Show content' content|
|Cleanup|Close Page|
## 6.10 AD.ADD.BT
| TC ID | AD.ADD.BT |
|:-:|--|
|Purpose|Adding Content Information|
|Requirements|6.1-6.2|
|Priority|L|
|Estimated Time Needed|1 min|
|Dependency|Admin should sign in the system.|
|Setup|Added content information|
|Cleanup|Close Page|
## 6.11 AD.EDT.BT
| TC ID | AD.EDT.BT |
|:-:|--|
|Purpose|Editing Content Information|
|Requirements|6.1-6.2|
|Priority| L|
|Estimated Time Needed|1 min|
|Dependency|Admin should sign in the system.|
|Setup|Edited Content Information|
|Cleanup|Close Page|
## 6.12 AD.DEL.BT
| TC ID | AD.DEL.BT|
|:-:|--|
|Purpose|Deleting Content Information|
|Requirements|6.1-6.2|
|Priority|L|
|Estimated Time Needed||
|Dependency|Admin should sign in the system.|
|Setup|Deleted Content Information|
|Cleanup| Close Page|
## 6.13 AD.LSTUS.BT
| TC ID | AD.LSTUS.BT |
|:-:|--|
|Purpose|List all users|
|Requirements|6.1-6.2|
|Priority|L|
|Estimated Time Needed|2 min|
|Dependency|Admin should sign in the system.|
|Setup|Listed all users|
|Cleanup|Close Page|
## 6.14 AD.SHWUS.BT
| TC ID | AD.SHWUS.BT |
|:-:|--|
|Purpose|Show user's information|
|Requirements|6.1-6.2|
|Priority|L|
|Estimated Time Needed|1 min|
|Dependency|Admin should sign in the system.|
|Setup|Listed all information for selected user.|
|Cleanup|Close Page|
## 6.15 AD.ADDUS.BT
| TC ID | AD.ADDUS.BT |
|:-:|--|
|Purpose|Adding user informations|
|Requirements|6.1-6.2|
|Priority|M|
|Estimated Time Needed|1 min|
|Dependency|Admin should sign in the system.|
|Setup|Adding to defining information for user|
|Cleanup|Close Page|
## 6.16 AD.EDTUS.BT
| TC ID | AD.EDTUS.BT |
|:-:|--|
|Purpose|Editing user informations|
|Requirements|6.1-6.2|
|Priority|M|
|Estimated Time Needed|1 min|
|Dependency|Admin should sign in the system.|
|Setup|Editing to defining information for user|
|Cleanup|Close Page|
## 6.17 AD.DELUS.BT
| TC ID | AD.DELUS.BT |
|:-:|--|
|Purpose|Deleting user' information|
|Requirements|6.1-6.2|
|Priority|M|
|Estimated Time Needed|1 min|
|Dependency|Admin should sign in the system.|
|Setup|Delete any information for user' information|
|Cleanup|Close page|
## 6.18 AD.SYSTR.BT
| TC ID | AD.SYSTR.BT |
|:-:|--|
|Purpose|Training system|
|Requirements|6.1-6.2|
|Priority|H|
|Estimated Time Needed| ? |
|Dependency|New data|
|Setup|Trained System with new data|
|Cleanup|Close page|
## 6.19 AD.ANLZ.BT
| TC ID | AD.ANLZ.BT |
|:-:|--|
|Purpose|Analyzing System|
|Requirements|6.1-6.2|
|Priority|H|
|Estimated Time Needed|5 min|
|Dependency|-|
|Setup|Analyzed all user/content information|
|Cleanup|Close page|
## 6.20 U.CNT.BT
| TC ID | U.CNT.BT |
|:-:|--|
|Purpose|Uploading Content|
|Requirements|6.1-6.2|
|Priority|H|
|Estimated Time Needed|2 min|
|Dependency|User should login to the system and uploading properly content type |
|Setup|Uploaded content|
|Cleanup|Close page|
## 6.21 U.EV.BT
| TC ID | U.EV.BT |
|:-:|--|
|Purpose|Estimate to emotion for visual data|
|Requirements|6.1-6.2|
|Priority|M|
|Estimated Time Needed|5 min|
|Dependency|User should sign in the system.|
|Setup|Estimated emotion for visual data|
|Cleanup|Close Page|
## 6.22 U.EF.BT
| TC ID | U.EF.BT |
|:-:|--|
|Purpose|Estimate to emotion for fusion data|
|Requirements|6.1-6.2|
|Priority|M|
|Estimated Time Needed|5 min|
|Dependency|User should sign in the system.|
|Setup|Estimated emotion for fusion data|
|Cleanup|Close Page|
## 6.23 U.EA.BT 
| TC ID | U.EA.BT|
|:-:|--|
|Purpose|Estimate to emotion for audio data|
|Requirements|6.1-6.2|
|Priority|M|
|Estimated Time Needed|5 min|
|Dependency|User should sign in the system.|
|Setup|Estimated emotion for audio data|
|Cleanup|Close Page|

## 6.24 U.LST.BT
| TC ID | U.LST.BT |
|:-:|--|
|Purpose|List all contents|
|Requirements|6.1-6.2|
|Priority|L|
|Estimated Time Needed|2 min|
|Dependency|User should sign in the system.|
|Setup|Listed all contents|
|Cleanup|Close page|
## 6.25 U.SHW.BT
| TC ID | U.SHW.BT|
|:-:|--|
|Purpose|Showing content' content|
|Requirements|6.1-6.2|
|Priority|M|
|Estimated Time Needed|2 min|
|Dependency|User should sign in the system.|
|Setup| Show content' content|
|Cleanup|Close Page|
## 6.26 U.ADD.BT
| TC ID | U.ADD.BT |
|:-:|--|
|Purpose|Adding Content Information|
|Requirements|6.1-6.2|
|Priority|L|
|Estimated Time Needed|1 min|
|Dependency|User should sign in the system.|
|Setup|Added content information|
|Cleanup|Close Page|








