Contents of Literature Review 
--- 

- [Abstract](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/Literature-Review#abstract) 
- [Introduction](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/Literature-Review#1introduction) 
- [Datasets](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/Literature-Review#2datasets) 
- [Preprocessing](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/Literature-Review#3preprocessing) 
   - Audio Preprocessing 
   - Visual Preprocessing 
- [Feature Extraction](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/Literature-Review#4feature-extraction) 
   - Audio Part
   - Visual Part
- [Fusion](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/Literature-Review#5fusion)
- [Model Training](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/Literature-Review#6model-training)
- [Experiment Results](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/Literature-Review#7experiment-results)
- [Conclusion](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/Literature-Review#8conclusion)
- [References](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Implementation-of-an-Audio-Visual-Emotional-Recognition-System/wiki/Literature-Review#references)

Abstract
---

The area of Audio-Visual Emotional Recognition has been extensively researched in the last decades but stays an open research problem. The objective of audio-visual recognition systems will be able to receive and process not only a human voice but also his/her face image in the form of recorded signals and will present information about the emotional state as an output. Many developments have been proposed in the literature, most particularly the application of Deep Learning methods to learn feature representations from videos. In this paper, this study aims to summarize the computer science research literature that relates to implementations of audio-visual emotional recognition system and we survey the broad computer science literature to assess how this area has been studied from a technological perspective. 

1.Introduction
---

Modern-day security systems rely heavily on bioinformatics, like speech, fingerprint, facial images and so on. Besides, determining the emotional state of the human by facial andspeechanalysis has an important placein human machine interaction(HMI) systems. Features that the human eye and ear cannot detect can contain importantcues for emotion detection.The use of emotion recognition has various intelligent systemsthat, customer satisfaction, online/traditional education, forensic offenders and so on. Therefore, recognizing human emotion has been an attractive task for data scientists. On the other hand, there are many challenges in emotional data evaluation such as a collection of proper datasets, definition of severalemotions to recognize, selection of the labeled data, etc. Due to the many challenging tasks under evaluation, HMI systems that are use multimodalknowledge and includecomputer vision and artificial intelligence technologies. 


2.Datasets
---

To accomplish research on audio-visual affect recognition, appropriate datasets are needed. A large amount of research in audio-visual emotional recognition has been conducted with private datasets. However, a few audio-visual video datasets were made available publicly for the research community in recent years.  

The process to acquire the audio-visual videos follows similar steps for most of the datasets. These are contained synchronous facial recordings of subjects with a frontal stereo camera and a half profile mono camera [1]. The target emotions that generally intended to elicit are the six basic ones that are anger, sadness, happiness, disgust, surprise, fear. Besides be aimed to elicit several mental states that are confused, thinking, concentrating, interested, and complaining.  

Table I presents a summary of the most used audio-visual emotion recognition datasets.  

 

| Dataset Name | Number of Subjects (Male/Female) | Age Range |                                    Emotions                                   | Number of Video Clips | Language(s)
|:------------:|:--------------------------------:|:---------:|:-----------------------------------------------------------------------------:|:---------------------:|:-------------------:|
|    BAUM-1    |            31 (18/13)            |   18-66   | Happiness, Sadness, Anger, Disgust, Fear, Surprise, Boredom, Interest, Unsure |          1502         | Turkish        |
|    BAUM-2    |           286 (118/168)          |    5-73   |     Neutral, Anger, Contempt, Disgust, Fear, Happiness, Sadness, Surprise     |          1047         | Turkish |
|     SAVEE    |              4 (4/0)             |   27-31   |          Anger, Disgust, Fear, Happiness, Neutral, Sadness, Surprise          |          480          |  English |
|    RAVDESS   |            24 (12/12)            |   21-33   |          Happy, Sad, Angry, Fearful, Surprise, Disgust, Neutral, Calm         |          4904         | English |
| eNTERFACE'05 |            %100 (%81/%19)	  |   	-     |  Anger, Disgust, Fear, Happiness, Sadness, Surprise			      |           1290	      | English |
| RML          |                  -        	  |   	-     |  Anger, Disgust, Fear, Happiness, Sadness, Surprise			      |          720	      | English, Mandarin, Urdu, Punjabi, Persian, Italian | 
|     AFEW    |            -	  |   	1-70     |  Anger, Disgust, Fear, Happiness, Sadness, Surprise, Neutral			      |           957	      | English |

#### TABLE I - COMMONLY USED AUDIO-VISUAL EMOTIONAL RECOGNITION DATASETS

3.Preprocessing
---
The preprocessing process, which is important in many problems, has an important place in the detection of emotion recognition from audio-visual. In many studies that audio-visual emotional recognition is seen that visual preprocessing and audio preprocessing are examined as two separate cases. The main preprocessing techniques at the end of the research are as follows.  

**3.1 Audio Preprocessing**

Mel spectrogram is used to be obtained in the preprocessing part of the audio part. The signals are divided into 40 milliseconds. The dividing frames are multiplied by the hamming window. A fast Fourier transform is applied. Then, a 25 bandpass filter is applied, and  MEL scale. Then, logarithm function is applied to the filter outputs to suppress the dynamic range. Previous outputs are arranged to generate the MEL spectrogram of the signal [2].  

Audio signals are preprocessed to reduce background noise. Voice Activity Detector Technique is used. Short-time zerocrossing rate (STZCR)  and short-time energy (STE)  features, and these steps follow that the speech signal x(m) in the time domain is divided into n frames, and the STZCR is calculated with the weighted average. After that, STZCR and STE are compared to determine whether the signal is present and finally the unwanted signals are discarded from the frames to be processed for feature extraction [4].  

**3.2 Visual Preprocessing**

The visual part consists of videos. The process to obtain the visual preprocessing methods follows similar steps. All videos in the dataset are generally divided into the same number of frames. Algorithms for frame selection are applied. The face region in the frame is cropped. After this processing steps that frame is converted grayscale and then the frame is resized. Thus, preprocessing is performed for the visual part. The following are some of the algorithms and methods used in the preprocessing process.  

The video is divided a certain number of frames, the histogram of each frame is calculated and then, the chi-square distance is used to find the difference between consecutive frames. Before the histograms are calculated, and face region in the data set is crop using the viola face recognition algorithm. If the face doesn't find in frame, this frame is ignored and continues the next frame. After the keyframe is selected, the frame is converted grayscale. The mean normalization, LBP and IDP also calculated per the keyframe and are selected keyframe. Thus, the frames to be used for feature extraction are determined [2].  

Face detection and localization are should be performed before image processing to remove unwanted background information. Viola-Jones (VJ) algorithm was proposed for this process from Kah Phooi Seng, et al. [4].  

Egils Avots, Tomasz Sapinski et al. preprocessing part, the video is divided into frames for visualbased features, that the purpose in doing so select mainframes from a video. When select mainframes, it is used difference of frame that is said as the sum of the difference between pixels. A pair of images provides the similarity ratio for frames.. The system averages the difference for the last 10 frames. If the new frame has a different value that is smaller than average 1.5, the frame is skipped. This operation is made to skip frames automatically. The Viola-Jones Algorithm is applied to cut the face area, from the main selected mainframes [6].  


4.Feature Extraction
---

Audio-visual emotional recognition has been studied from many perspectives, yielding multiple alternatives for feature extraction. It is examined in two groups that are audio preprocessing and visual preprocessing as that below.  

**4.1 Audio Part**

M. S. Hossain and G. Muhammad proposed a 2D CNN architecture. They proposed 4 convolution layers and 3 pooling layers. Then, last layer is a fully connected neural network with two hidden layers. After that, they applied A SoftMax function the output. The output of the SoftMax is then fed into the fusion part [2].  

Carl Busso, Zhigang et al. proposed a Maximum Likelihood Bayes classifier (MLB), K-nearest neighboorhood (KNN) and Kernel Regression (KR) for feature extraction. MFCC were used to train the Hidden Markov Model (HMM). They proposed, recognized the four emotions, and six archetypal emotion classifications of power coefficients used 12 MEL-based train the Markov model [3].  

Egils Avots, Tomasz Sapinski et al. when extracting the feature of the audio part, centers on the non-linguistic properties of the audio signal. Then, they have extracted MFCCs, which are calculated for a 400-millisecond moving window with a step size of 200 millisecond. Thus, the property vector has obtained. For MFCC, there are used parameters that are pre emphasis 20 filter bank channels, coefficient 0.97, 13 cepstral coefficients, 3700 Hertz upper-frequency limit, and 300 Hertz lower frequency limit [6].  

Wang and Guan et al. proposed employ  intensity, pitch, and the first 13 MFCC features on audio feature extraction.  [7].  

**4.2 Visual Part**

M. S. Hossain and G. Muhammad proposed a 3D CNN architecture for video signals. They used 8 convolution layers, 5 pooling layers and, 2 fully connected layers. A softmax layer follows the fully connected layers and also include one filters. The given input to the model is 16 keyframes as an RGB color and then resized to 227 × 227. Output of the softmax is then fed into the fusion part [2].  

Carl Busso, Zhigang et al. 10-dimensional feature vector has used to dynamic model HMM and then during feature extraction has split the data into five blocks that are the eyebrow, forehead, low eye, left cheek and right cheek area. Then defined a local source of coordinates for each frame. Then provided these by reducing data collected on each frame of the video to a 4-D property vector [3].  

Li-Minn Ang, Kah Phooi Seng et al. have proposed made feature extraction for a face with the approach found in the steps below. A feature extraction techniques have used Bi-directional Principal Component Analysis (BDPCA) and Least Square Linear Discriminant Analysis (LSLDA) to differentiate and extract the visual features among 6 emotion classes [4].  

Egils Avots, Tomasz Sapinski, et al. have made that tagging facial images according to emotions before feature extraction and then, trained using Convolutional Neural Network (CNN - AlexNet Architecture) [5]. The transfer learning approach is used when training. Then, images are randomly transformed in X and Y directions in the range of -30 to 30 pixels to ensuring that CNN learns general features. For CNN hyper tuning, most significant parameters can be found that are Bias Learn Rate Factor is 20, Weight Learn Rate Factor is 20, Mini Batch is that 10 Initial Learn Rate is 1e-4, Max Epochs is 10, Validation Patience is Inf and, Validation Frequency is 3 [6]. 

 

Wang and Guan et al. used the Gabor filter bank of 8 orientations and 5 scales, and obtain Gabor coefficients for each facial image. Gabor coefficients are included in Local Binary Patterns (LBP) and Local Phase Quantization. From visual features also used Long ShortTerm Memory (LTSM) and CNN for video feature extraction [7]. 


5.Fusion
---

The data obtained from audio and video files are classified by the fusion algorithm. The fusion algorithms of the articles that we reviewed in this section are explained below.  

M. S. Hossain and G. Muhammad have proposed ELM model for fusion. The ELM has a feed-forward network, and single hidden layer. In this proposed system, they used two ELM's. After feature extraction has implemented, the outputs have obtained are given to the input of the ELM. ELM-1 has 100 neurons, ELM-2 is that 250. The outputs have using the softmax function and then, fed into the model training part [2].  

There are two approximations to fusion that are feature level and score level. In this study, score level approach has preferred. A sliding window has applied to the speech signal for the audio path. With this window, audio files are processed continuously, and emotions are defined. A similar method was applied in the visual path [4]. 

To achieve a single prediction result in the fusion section, Egils et al. made a value of 6 points corresponding to the accuracy they had previously classified from audio and visual. The highest of these possibilities represents the necessary emotional state, the label. Thus, the decision level algorithm is combined [6].  

Zeng et al. proposed to use a Multi-stream Fused Hidden Markov Models (MFHMM) to applied model level fusion. The Multi-stream Fused Hidden Markov Models (MFHMM) has pieced together bi-modal knowledge from visual-audio flow in terms of the greatest mutual information criterion and entropy principle [7].  

Lin et al. proposed emotion recognition for audio and visual flows are used an error weighted semicoupled  HMM. Tripled Hidden Markov Models (THMM) is accepted to audio-visual emotional recognition [8].   


6.Model Training
---

The outputs of the fusion are given as an inputs to the model that is trained according to these data and provides a classification of the video by emotional states. The techniques used in the articles are described are that below.  

The outputs of the ELM is the input to the Support Vector Machine (SVM) for M. S. Hossain and G. Muhammad's proposed system. They tried two kernels for Support Vector Machine (SVM) that are Radial Basis Function (RBF) and Polynomial. Radial Basis Function (RBF) has accomplished good in the testing [2].  

Carl Busso and Zhigang et al. used SVC (Support Vector Machine) with polynomial kernel functions (2nd order) for hyper parameters. Result of this SVC (Support Vector Machine) for emotion recognition, seen that SVC (Support Vector Machine) better than statistical classifiers. Then used the LOOCV (Leave-One-Out Cross-Validation) for the resampling method [3].

7.Experiment Results
---
In this paper, 5 articles were examined. [2][3][4][6][7] Algorithms, preprocessing methods, feature extraction and fusion part, used in audio-visual emotional recognition system are explained in the upstairs sections. In this section, the accuracy rates obtained from those examined articles are shown.  

| Reference Number |                                  Method                                 |       Database      | Accuracy(%) |
|:----------------:|:-----------------------------------------------------------------------:|:-------------------:|:-----------:|
|         [2]        | 2D CNN for audio, 3D CNN for visual, ELM-based fusion, SVM (RBF Kernel) | eNTERFACE, Big Data | 86.4 - 99.9 |
|         [3]         |  MLB, KR, K-nearest Neighbors (KNN), Support Vector Machine (SVM)                                                                       |  Own Dataset                   |       80 - 91      |
|         [4]         | (BDPCA+LSLDA+OKL-RBF), SNMF, MFA, GSNMF, NGE, DSNGE, Deep networks,                                                                              | ORL, YALE, CK+, ENTERFACE’05, RML                    | 98.50 - 99.50 - 96.11 - 86.67 - 90.83             |
|         [6]        |   MFCC,SVM for audio, CNN (AlexNet) for visual, CNN for fusion                                                                    | SAVEE, RML, eNTERFACE, AFEW                    |   94.33 - 60.20 - 48.31 - 94.68          |
|       [7]           | CNN, 3D CNN, MFCC, LTSTM, LBP, LPQ                                                                     |eNTERFACE, RML, BAUM-1|     77.55 - 92.34        |

#### TABLE II - SUMMARY OF LITERATURE REVIEW ON EMOTION RECOGNITION FROM AUDIO-VISUAL MODALITY

8.Conclusion
---

In this literature review, more than 8 articles have been reviewed and summarized in the sections above. In recent years, investigators have recommend a diversity of methods for audio-visual emotional recognition. While distinguishing human emotions leavings a challenging task, with the developments in the field of deep learning, error rates have decreased notably. 

References
---
[1] Onur Önder, Sara Zhalehpour, and Çiğdem Eroğlu Erdem. A Turkish Audio-Visual Emotional Database. In 2013 21st Signal Processing and Communications Applications Conference (SIU), PAGES 1-2, April 2013.

[2] M. S. Hossain and G. Muhammad. Emotion Recognition Using Deep Learning Approach from Audio-Visual Emotional Big Data. Information Fusion, VOL. 49, PP. 69-78, September 2019.

[3] Carlos Busso, Zhigang Deng, Serdar Yildirim, Murtaza Bulut, Chul Min Lee, Abe Kazemzadeh, Sungbok Lee, Ulrich Neumann, Shrikanth Narayanan. Analysis of Emotion Recognition using Facial Expressions, Speech and Multimodal Information. Proceedings of the 6th International Conference on Multimodal Interfaces, October 2014

[4] Kah Phooi Seng, Li-Minn Ang, Chien Shing Ooi. A Combined Rule-Based & Machine Learning
Audio-Visual Emotion Recognition Approach. IEEE Transactions on Affective Computing, VOL. 9, NO. 1, January-March 2018

[5] Krizhevsky, A., Sutskever, I., Hinton, G.E.: Imagenet classification with deep convolutional neural networks. Advances in Neural Information Processing Systems, pp. 1097–1105 (2012)

[6] Egils Avots, Tomasz Sapinski, Maie Bachmann, Dorota Kaminska. Audiovisual Emotion Recognition in Wild. Machine Vision and Applications, VOL. 30, ISSUE 5, PAGES 975-985, 19 July 2018

[7] Shiqing Zhang, Shiliang Zhang, Tiejun Huang, Wen Gao, and Qi Tian. Learning Affective Features With a Hybrid Deep Model for Audio–Visual Emotion Recognition. IEEE Transactions on Circuits and Systems for Video Technology, VOL. 28, ISSUE 10, October 2018

[8] Jen-Chun Lin, Chung-Hsien Wu, and Wen-Li Wei. Error Weighted Semi-Coupled Hidden Markov Model for Audio-Visual Emotion Recognition. IEEE Transactions on Multimedia, VOL. 14, ISSUE 1, February 2012


