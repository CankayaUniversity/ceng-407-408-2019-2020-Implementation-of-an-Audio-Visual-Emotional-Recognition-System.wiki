Table of Contents
=====
1. [Introduction](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/System-Design-Document-(SDD)#1introduction)
   1. [Purpose](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/System-Design-Document-(SDD)#11-purpose)
   2. [Scope of Project](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/System-Design-Document-(SDD)#12-scope-of-project)
   3. [Glossary](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/System-Design-Document-(SDD)#13-glossary)
   4. [References](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/System-Design-Document-(SDD)#14-references)
   5. [Overview of the Document](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/System-Design-Document-(SDD)#15-overview-of-the-document)
   6. [Motivation](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/System-Design-Document-(SDD)#16-motivation)
2. [Design Overview](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/System-Design-Document-(SDD)#2design-overview)
   1. [Description of a Problem](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/System-Design-Document-(SDD)#21-description-of-a-problem)
   2. [Technologies Used](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/System-Design-Document-(SDD)#22-technologies-used)
   3. [Architecture Design](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/System-Design-Document-(SDD)#23-architecture-design)
      1. [Design Approach](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/System-Design-Document-(SDD)#231-design-approach)
         1. [Class Diagram](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/System-Design-Document-(SDD)#class-diagram)
         2. [Activity Diagram](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/System-Design-Document-(SDD)#activity-diagram)
         3. [Database Diagram](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/System-Design-Document-(SDD)#database-diagram)
      2. [Architecture Design of a Audio-Visual Emotional Recognition](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/System-Design-Document-(SDD)#232-architecture-design-of-a-audio-visual-emotional-recognition)
         1. [Admin Menu](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/System-Design-Document-(SDD)#admin-menu)
         2. [User Menu](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/System-Design-Document-(SDD)#user-menu)
       
3. [Use Case Realization](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/System-Design-Document-(SDD)#3use-case-realization)

   3.1 [External Interface Requirements](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/System-Design-Document-(SDD)#31-external-interface-requirements)

   1. [Project Components](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/System-Design-Document-(SDD)#311-project-components)
   2. [GUI Design](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/System-Design-Document-(SDD)#312-gui-design)

4. [Detection](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/System-Design-Document-(SDD)#4detection)

5. [References](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/System-Design-Document-(SDD)#5references)

List of Figures
===
Figure I - Project Overview

Figure II - Project Work Plan

Figure III - Class Diagram

Figure IV - Register Login Activivty Diagram

Figure V - User Activity Diagram

Figure VI - Admin Activity Diagram

Figure VII - Database Diagram

Figure VII - Project Components

Figure IX -  System Overview

***

1.Introduction
====
1.1 Purpose
---
The purpose of this Software Design Document (SDD) is explaining the system which is called audio-visual emotional recognition. This system goal to provide recognition of emotions from an image, speech, and video. 

![Emotion Recognition Diagram](https://i.hizliresim.com/zGZbJg.png)
Figure I - Project Overview

The aim of our project is to measure customer satisfaction by identifying feelings in any corporate or non-corporate company. It also provides some specific analysis results and leads to ideas that can move the company forward.

Besides, this document is written at a level that can be understood when read by an engineer who has been involved in any project not have to be a computer engineer.

1.2 Scope of Project
---
Modern day security systems rely heavily on bio-informatics, like as speech, fingerprint, facial images and so on. Besides, determination of a user’s emotional state with facial and voice analysis plays a fundamental part in man-machine interaction (MMI) systems, since it employs non-verbal cues to estimate the user’s emotional state. Therefore, recognizing human emotion has been an attractive task for data scientists. On the other hand, there are many challenges in emotional data evaluation such as collection of proper datasets, definition of number of emotions to recognize, selection of the labelled data, etc. Due to the many challenging tasks under evaluation, MMI systems that utilize multimodal information about their users' current emotional state are interest of the computer vision and artificial intelligence communities. 

In this study a software algorithm will be implemented for extracting emotion related features from image and speech signals. Then we will infer an emotional state by designing a decision algorithm. Open source software algorithms will be utilized to implement the recommended system. The project will be directed as an interdisciplinary study and will be carried out as a joint work with a group. Emotional image recognition and emotional speech recognition systems will be designed separately. As an interdisciplinary study, image and speech related systems are combined with a decision algorithm. For this purpose, a theoretical study will be directed for decision algorithms for audio visual recognition systems. After implementation of the audio-visual emotional system, image and speech related features can be extracted from an input audio visual signal. Afterwards, emotional situation of a user will be estimated. The developed system will be tried on some English dataset and the performance of the system will be tested.

A software program will be designed and developed for an Audio-Visual Emotional Recognition System. The system will be able to receive and process not only a human voice but also his/her face image in the form of recorded signals and will present information about the emotional state as an output. 



1.3 Glossary
---

| Term | Definition |
|:----:|----------|
|   SDD   |Software Design Document      |
|   Admin    | Person who manage the system         |
| User     | Person who wants to know the situation of emeotion        |
|   Content     | Image-Speech-Video |



1.4 References
---
[[1] IEEE. "IEEE Std 1016-2009 IEEE Standard for Information Technology-System Design-Software Design Descriptions". IEEE Computer Society. July, 20 2009.](http://cengproject.cankaya.edu.tr/wp-content/uploads/sites/10/2017/12/SDD-ieee-1016-2009.pdf)
 



1.5 Overview of the Document
---
The rest of this document is organized as follows: Chapter 2 is written to provide an overview of the design of the project and to guide engineers on how to implement the system.
Chapter 3 describes the realization of the use case.
Finally, chapter 4 describes how to perform the emotion detection process and the fusion algorithm.

1.6 Motivation
---
We are engineering senior students who are excited, love research, and enjoy learning and producing new things. Our team is composed of two Computer Engineering students and two Electronic and Communication Engineering students. we think that working in a multidisciplinary project has a lot to teach. We are interested in speech processing, image processing and artificial intelligence fields. We aimed to develop ourselves more by choosing our project to cover these issues. Actually, learning new things. That is all our motivation.

***

2.Design Overview
===

2.1 Description of a Problem
---
Our problem in this project is to emotions and their definitions. We want to define emotions both speech and image separately. Then combine it with the fusion algorithm and improve the before developed methods.

2.2 Technologies Used
---
This software will communicate with Python to run image, audio and audio-visual processing functions, and the software will be developed with the Python language. The software will also update itself periodically to ensure high accuracy for optimal performance.
The target platform will be Microsoft Windows, Linux and macOS and JetBrains PyCharm will be the development environment.



2.3 Architecture Design
---
2.3.1 Design Approach
---
While developing the project, we have decided to use Scrum which is an agile software development methodology. Scrum; is one of the project management methodologies and it is used to manage complex software processes. In performing this management, it split the whole and follows a method based on repetition. It provides that the target is achieved through regular feedback and planning. It has a structure that is flexible for needs and open to innovations. Communication and teamwork are very important. [1]

The one most advantage of scrum is that reviewing each sprint before moving to another that testing is conducted throughout the process, so permits teams to change the scope of the project at whatever point and libraries. 

In Gantt chart shown in Figure II, represents working phases and durations of our senior project. By using Gannt chart we divided our tasks into small pieces and we visualize flow of our project.

![Project Plan](https://i.hizliresim.com/6Dzl2k.jpg)

Figure II - Project Work Plan

* ### Class Diagram

![Class Diagram](https://i.hizliresim.com/vaBQED.png)

Figure III - Class Diagram

* ### Activity Diagram
![Register/login Activity Diagram](https://i.hizliresim.com/LvqYOo.png)
Figure IV - Register and Login Activity Diagram
![User Activity Diagram](https://i.hizliresim.com/r0bmJm.png)
Figure V - User Activity Diagram 
![Admin Activity Diagram](https://i.hizliresim.com/1pA2Gj.png)
Figure VI - Admin Activity Diagram 

* ### Database Diagram

![image](https://i.hizliresim.com/VQ1Zmn.png)

Figure VII - Database Diagram

2.3.2 Architecture Design of a Audio-Visual Emotional Recognition
---
* ###   Profile Management

Summary: When user and admin first entered within the system, they come across the authentication menu. Admin and user can use the functions that are Sign Up, Login and Exit.

**Initial Step by Step Description:**
Users and admin must login the system.
If the username and password is invalid that should re-login.
Admin and user can exit from the system.

*  ###  Admin Menu

Summary: The admin is authorized to intervene in the system.

**Initial Step by Step Description:**
1. Admin can see all uploaded or recorded content in the system.
2. Admin can train or test the system using these contents.
3. Admin can analyze data statistics in content. (E.g. Female/Male ratio, age range)
4. Admin can view content and edited, deleted and added content's information.

* ### User Menu

Summary: User is able to use the following function: Record Content, Upload Content, Get Result, also Show, Edit, Add and Delete in Content Informations.

**Initial Step by Step Description:**
1. If user selects Record Content, asks the user what kind of video/image/sound file to save.
     1. If user selects video, the system will be activate camera and microphone.
     1. If user selects image, the system will be activate just camera.
     1. If user selects sound, the system will be activate just microphone.
After file type is selected, the system will start recording.

2. If user selects Upload Content, the system will wait for you to upload files from your computer. Also, it accepts some format (mp4, png/jpeg, waw).
3. After user have uploaded or recorded content, optionally can enter, view, delete or edit content's information.
4. If user selects Get Result; after user have uploaded or recorded content, the system will give you the result as a emotion's value.

***

3.Use Case Realization
====

![Project Components](http://i.hizliresim.com/r0bLga.png)

Figure VIII - Project Components

3.1 External Interface Requirements
---
All systems of the project are shown in the block diagram in the Figure VIII. 
### 3.1.1 Project Components


### 3.1.2 GUI Design

GUI is designed to allow users and administrators to easily use the audio-visual emotional recognition software developed. GUI consists of three main headings. These headings are Main Menu, About, Exit. There are 2 sub-titles in the Main Menu. These sub-titles, Sign Up and Login. The user or administrator can easily register and use the system. The user and administrator have different uses. The user can upload audio, image, and video and learn the emotion from these files. The administrator has access to all attached files as well as all of these. About title contains information about the software and gui. The exit title is used to exit the gui.


4.Detection
===
In this project, audio and video acquisition technique was used to create Audio-Visual emotion recognition. First, as shown in the Figure IX, the audio and video data from the video is preprocessed separately. Then the data from both the image and the speech goes through feature extraction. The features obtained as a result of this process are given to the fusion algorithm. The data from the Fusion algorithm shows us the emotion after the model training we selected.

![image](http://i.hizliresim.com/r0bBzz.png)

Figure IX - System Overview

5.References
===

[1] What is Scrum? Available: https://www.scrum.org/resources/what-is-scrum