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

Modern-day security systems rely heavily on bio-informatics, like speech, fingerprint, facial images and so on. Besides, the determination of a user’s emotional state with facial and voice analysis plays a fundamental part in man-machine interaction (MMI) systems, since it employs non-verbal cues to estimate the user’s emotional state. Therefore, recognizing human emotion has been an attractive task for data scientists. On the other hand, there are many challenges in emotional data evaluation such as the collection of proper datasets, the definition of several emotions to recognize, the selection of the labeled data, etc. Due to the many challenging tasks under evaluation, MMI systems that utilize multimodal information about their users' current emotional state are the interest of the computer vision and artificial intelligence communities.

In this study, a software algorithm will be implemented for extracting emotion-related features from image and speech signals. This is called audio-visual emotional recognition. Audio-visual is electronic media have both a sound and a visual component such as television, online live theatre, and video. Audiovisual signals in education, entertainment sector, academic field, etc. used in places.

This paper is organized as follows: we start by evaluating a list of datasets that are available such systems. We then describe the techniques used for each process of the pipeline for training a system: Preprocessing, Feature Extraction, Fusion and Model Training, and finally we summarize the recent progress and potential areas for research.

2.Datasets
---

To accomplish research on audio-visual affect recognition, appropriate databases are needed. A large amount of research in audio-visual emotional recognition has been conducted with private datasets. However, a few audio-visual video datasets were made available publicly for the research community in recent years.

The process to acquire the audio-visual videos follows similar steps for most of the datasets. These are contained synchronous facial recordings of subjects with a frontal stereo camera and a half profile mono camera. The test subjects first watch visual or audio-visual stimulation on a screen in front of them, which are designed to elicit determined emotions and mental states. They answer questions about visual stimulants [1]. The target emotions that generally intended to elicit are the six basic ones that are happiness, anger, sadness, disgust, fear, surprise. Besides be aimed to elicit several mental states that are confused, thinking, concentrating, interested, and complaining.

Table I presents a summary of the most commonly used audio-visual emotion recognition datasets.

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

Mel spectrogram is used to be obtained in the preprocessing part of the audio part. The signals are divided into 40 milliseconds. The dividing frames are multiplied by the hamming window. A fast Fourier transform is applied. Then, a 25 bandpass filter is applied and the center frequencies of the filters are distributed on a mel scale. The logarithm function is applied to the filter outputs to suppress the dynamic range. Previous outputs are arranged to generate the mel spectrogram of the signal. [2]

Audio signals are preprocessed to reduce background noise. Voice Activity Detector Technique is used for this process. The VAD technique uses the short-time energy (STE) and short-time zero-crossing rate (STZCR) features, and these steps follow that the speech signal x(m) in the time domain is divided into n number of frames, and the STZCR is calculated from the weighted average from the number of times the speech signal changes sign within a time window, and then STE and STZCR are compared to determine whether the signal is present and finally the unwanted signals are discarded from the frames to be processed for feature extraction. [4]

**3.2 Visual Preprocessing**

The visual part consists of videos. The process to obtain the visual preprocessing methods follows similar steps. All videos in the dataset are generally divided into the same number of frames. Algorithms for frame selection are applied. The face region in the frame is cropped. After this processing steps that frame is converted grayscale and then the frame is resized. Thus, preprocessing is performed for the visual part. The following are some of the algorithms and methods used in the preprocessing process.

The video is divided into a certain number of frames, the histogram of each frame is calculated and then, the chi-square distance is used to find the difference between consecutive frames. Before the histograms are calculated, the face region in the data set is crop using the viola face recognition algorithm. If the face doesn't found in frame, this frame is ignored and continues the next frame. After the keyframe is selected, the frame is converted grayscale. The mean normalization, LBP and IDP also calculated per the keyframe and are selected keyframe. Thus, the frames to be used for feature extraction are determined. [2]

Face detection and localization are should be performed before image processing to remove the facial region and remove unwanted background information. Viola-Jones (VJ) algorithm was used for this process. [4]

Egils Avots, Tomasz Sapinski et al. preprocessing part, the video is divided into frames for visual-based features, that the purpose in doing so select mainframes from a video. When select mainframes, it is used numerical frame difference that is said as the sum of the absolute difference between pixels. An image pair supplies a score of similarity for frames. The system averages the difference values for the last 10 processed frames.  If the new frame has a different value that is less than average 1.5, the frame is skipped. This operation is made to skip frames automatically. The Viola-Jones Algorithm is applied to cut the face area, from the main selected mainframes. [6]



4.Feature Extraction
---

Audio-visual emotional recognition has been studied from many perspectives, yielding multiple alternatives for feature extraction. It is examined in two groups that are audio preprocessing and visual preprocessing as that below.

**4.1 Audio Part**

M. S. Hossain and G. Muhammad proposed a 2D CNN architecture for speech signals. There are four convolution layers and three pooling layers. The last layer is a fully connected neural network with two hidden layers. A softmax function is applied to the output of the fully-connected layer. The output of the softmax is then fed into the fusion part. [2]

Carl Busso, Zhigang et al. proposed a Maximum Likelihood Bayes classifier (MLB), Kernel Regression (KR) and K-nearest neighbors (KNN) for feature extraction. Mel-frequency cepstral coefficients (MFCC) were used to train the Hidden Markov Model (HMM). Recognized the four emotions, and six archetypal emotion classifications of power coefficients used 12 mel-based speech signals to train the Markov model. [3]

Egils Avots, Tomasz Sapinski et al. when extracting the feature of the audio part, focuses on the non-linguistic properties of the audio signal. Then, they have extracted Mel-frequency cepstral coefficients (MFCCs), which are calculated for a 400 ms sliding window with a step size of 200 ms. Thus, the property vector has obtained. One feature vector consists of 34 parameters, the first 21 represent the global audio features and the remaining 13 coefficients represent the local MFCC. For MFCC feature extraction, there are used parameters that are preemphasis coefficient 0.97, 20 filter bank channels, 13 cepstral coefficients, 300 Hz lower frequency limit and 3700 Hz upper-frequency limit. [6]

Wang and Guan et al. proposed employ pitch, intensity, and the first 13 MFCC features on audio feature extraction tasks. Mel-frequency Cepstral Coefficient (MFCC) is the most well-known spectral features since it is used to model the human auditory perception system. MFCC contains sound quality features that are formulas, spectral energy distribution, harmonics-noise ratio and so on. [7]

**4.2 Visual Part**

M. S. Hossain and G. Muhammad proposed a 3D CNN architecture for video signals. There are eight convolution layers and five max-pooling layers. In the end, there are two fully-connected layers. A softmax layer follows the fully-connected layers. The stride of the filters is one. The input to the model is 16 keyframes (RGB) resized to 227 × 227. The output of the softmax is then fed into the fusion part. [2]

Carl Busso, Zhigang et al. 10-dimensional feature vector has used to dynamic model HMM and then during feature extraction has split the data into five blocks that are the forehead, eyebrow, low eye, right cheek and left cheek area. Then defined a local source of coordinates for each frame. Then provided these by reducing spatial data collected from markers in each frame of the video to a 4-dimensional property vector per sentence. [3]

Kah Phooi Seng, Li-Minn Ang, et al. have made feature extraction for a face with the approach found in the steps below. A combination of feature extraction techniques has designed using the Bi-directional Principal Component Analysis (BDPCA) and LeastSquare Linear Discriminant Analysis (LSLDA) to extract and discriminate the visual features amongst the six emotion classes. A new data fusion scheme called Optimized Kernel-Laplacian Radial Basis Function (OKL-RBF) neural classification is proposed for the back-end processing in the visual path. Kernel and Laplacian mappings have first used to compute the similarities of the attribute-based and the relation-based (graph) information from the visual features in parallel. The kernels and Laplacians matrices have then optimized and merged to form an optimal Kernel-Laplacian matrix. Together with the mappings and optimized clustering, the radial basis function (RBF) neural network performs the classification. [4]

Egils Avots, Tomasz Sapinski, et al. have made that facial images are labeled according to their emotions, before feature extraction and then, trained using Convolutional Neural Network (CNN - AlexNet Architecture) [5]. The transfer learning approach is used when training. The transfer learning approach is where a pre-trained network is used as a starting point to learn a new task. Then, images are randomly translated in X and Y directions in the range of −30 to 30 pixels to ensuring that CNN learns general features. For CNN tuning, according to recommended setup based on MATLAB documentation, most important parameters can be found that are Weight Learn Rate Factor = 20, Bias Learn Rate Factor = 20, Mini Batch Size = 10, Max Epochs = 10, Initial Learn Rate = 1e-4, Validation Frequency = 3, Validation Patience = Inf. [6]

Wang and Guan et al. used the Gabor filter bank of 5 scales and 8 orientations extract high dimensional Gabor coefficients from each facial image. Gabor coefficients are included in Local Binary Patterns (LBP) and Local Phase Quantization. From visual features also used Long Short-Term Memory (LTSM) and CNN for video feature extraction. [7]




5.Fusion
---

The data obtained from audio and video files are classified by the fusion algorithm. The fusion algorithms of the articles that we reviewed in this section are explained below.

M. S. Hossain and G. Muhammad proposed ELM-based fusion. The ELM is based on a single hidden layer feed-forward network. In this proposed emotion recognition system, they used two ELMs successively for fusion. After the feature extraction is performed, the outputs obtained are given to the input of the ELM. ELM-1 has that the number of hidden layer neuron is 100, and ELM-2 is that 250. The output scores are converted into probabilities using the softmax function and then fed into the model training part. [2]

There are two approaches to fusion. These approaches are feature-level fusion approaches and score-level fusion approaches. In this study, the score-level approach was preferred. For the audio path, a sliding window is applied to the speech signal. With this window, audio files are processed continuously and emotions are defined. A similar method was applied in the visual path. [4]

To achieve a single prediction result in the fusion section, Egils et al. made a value of 6 points corresponding to the accuracy they had previously classified from audio and visual. The highest of these possibilities represents the necessary emotional state, the label. Thus, the decision level algorithm is combined. [6]

Zeng et al. proposed to employ a Multi-stream Fused Hidden Markov Models (MFHMM) to implement model-level fusion. MFHMM combines bimodal information from audio and visual streams in terms of the maximum entropy principle and the maximum mutual information criterion. [7] 

Lin et al. emotion recognition for audio and visual streams are employed an error weighted semi-coupled Hidden Markov Models (HMM). Tripled Hidden Markov Models (THMM) is adopted to perform audio-visual emotion recognition. [8]


6.Model Training
---

The probability distribution of the outputs of the fusion part is the input to the model. The model is trained according to these data and provides a classification of the video by emotional states. The techniques used in the articles are described are that below.

The probability distribution of the outputs of the ELM fusion is the input to the SVM for M. S. Hossain and G. Muhammad's proposed system. They tried two kernels for SVM that are Radial Basis Function (RBF) and Polynomial. The RBF kernel has performed better in the experiments. RBF the optimization parameter of the SVM was set to 1 and the kernel parameter was 1.5. [2]

Carl Busso and Zhigang et al. used a support vector machine classifier (SVC) with 2nd order polynomial kernel functions. Result of this SVC for emotion recognition, seen that SVC better than statistical classifiers. Then used the leave-one-out cross-validation for the resampling method. [3]

7.Experiment Results
---
In this paper, 5 articles were examined. [2][3][4][6][7] Algorithms, preprocessing methods, feature extraction and fusion part, used in audio-visual emotion recognition system are explained in the above sections. In this section, the accuracy rates obtained from those examined articles are shown.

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

In this literature review, more than 8 articles have been reviewed and summarized in the sections above. Over the last years, researchers have proposed a diversity of methods for audio-visual emotional recognition. While distinguishing human emotions remains a challenging task, error rates have dropped significantly by the reason of progress in deep learning.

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


