### Abstract
In today’s world, after heart and lung diseases, cancer is the second biggest health issue that causes death. According to World Health Organization data; because of various cancer types particularly lung cancer; only in 2018,  9.6 million people lost their lives. In recent technological surveys done with latest technological tools, it is ascertained that detecting cancer and tumor on early stages has important value on extending patients lives. MR imaging is one of the technological tool used in medical that helps doctors to detect and see healthy and sick tissues. It has a number of advantages over other imaging techniques, including high soft tissue contrast. There has been various algorithms developed to process MR images. These algorithms gave different results depending on data sets and anatomic structures of images. Increasing computation of these algorithms and getting fattest, accurate results will make the patients start early treatment and will get ahead of possible bad outcomes. In this study, we aimed to improve developed algorithms to detect brain tumor area. This way we can help doctors to detect brain tumors in early ages. We will use MR images taken by TCIA’s official website and use brain tumor segmentation methods to detect its location.

**Keywords:** brain tumor, mr image, machine learning, image processing, artificial intelligence, deep learning


### Introduction
MRI is also an advance procedure of image analysis which provides valuable knowledge about both the pathology of individual tissues. Through radiology it's often used to imagine the morphology of the bodies. The rather precise photographs of the skin are created in any way. MR Image is especially valuable in cognitive (cerebellum), cardiac, in addition to oncological (disease) imaging since it offers a much better distinction between certain various muscle tissues of the system compared to computational tomography (CT). MR Images is special than CT, which does not use radiation, yet correlates with quite an powerful magnetic area in the system with both the harmful magnetic properties of the hydrogen atoms in oil [1].

 T1-weighted Mr Image scans show large-fat tissue (like brain tissue) appear bright and liquid-filled compartments (WFCs) seem dark. That is perfect for anatomical presentation. Compartiments filled with water (such as CSF compartments) seem bright on T2-weighted tests, and tissue with high fat content (such as white matter) appear dark. That's good at showing anatomy, as most, but not all, tumors (damaged tissue) usually develop edema and are correlated with an increase in water content. Adding an extra RF pulse and external modulation of the magnetic gradients may turn a T2-weighted sequence in to a FLAIR sequence in which free water is now black, but highly vascularized tissue stay light. In fact, this series is actually the most effective way to assess the brain for demyelinating disorders, like MS [2].
Brain tumor seems to be the mass that occurs from an unregulated and abnormal proliferation of cells in the brain. In general, brain tumors are categorized through three common forms: harmless (noncancer), pre-malignant (pre-cancer stage), cancerous (cancer) tumor. Harmless tumors are small-grade, anti-cancerous brain tumors which grow very slowly, alienate healthy tissue but do not penetrate the normal tissue covering it. Malignant brain brain tumor is a cancerous brain tumor that develops exponentially, affecting the healthy tissue surrounding it [3 ]. Tumors are categorized on the principle of the four intra-tumoral characteristics: "edema," "anti-enhancing (solid) core," "necrotic (or liquid-filled) core," and "strong center." All higher and lower level instances are annotated individually with various structures. Human specialists say each segmentation map through three classes namely "whole" tumors (including four groups of tumors), the "heart" tumor (including groups of tumors excluding edema), as well as the "weak" tumor (including the "active center").Throughout FLAIR, T2-weighted images and much more prone to suspected neural disease, the perifocal edema and core areas often appear[4 ].
The main challenges of brain tumor segmentation are its various sizes, shapes, and appearance at different locations. Leading to mass impact or oedema, the deformity of surrounding tissues in the brain often muddies segmentation of  the head tumor[5 ]. The artifacts and noise are other obstacles in brain tumor segmentation [6][7]. For the segmentation pattern recognition technique is widely used [8]. The tumor can be segmented as the outlined of the tissues. The tumor mass effect can change the normal tissues. The segment of gliomas is important for treatment. Images can also be examined using either MRI or Computated Tomography (CT) tests. Accurate classification of medical imaging is needed for clinical diagnosis [9][10]. Many papers are explored on this topic with solutions and many of the researchers do not know about which is the best paper to continue their new research [11].
Throughout this analysis we seek to improve most of the algorithms that have been developed through segmentation of brain tumors and image processing. The main challenge of medical imaging is the development of tools which can identify the existence and position of the tumor in its earlier stage. The reason behind is that there are types of tumors and types of MRI images, thus if the dataset will not homogeneous, that means, if similar models will be trained, accuracy will only high for same type of tumor MRI images. That leads to biased results. Our main goal for this project is to detect tumor location in brain MRI images and we are going to achieve this goal by using image processing in addition to machines learning algorithm like K- Means, Decision Tree, Support Vector Machine. We firstly input MRI data sets we get from TCIA’s official website. Than we will implement preprocessing methods to images to reduce noise and to increase accuracy of segmentation methods. After preprocessing we will implement segmentation methods, preferably Hybrid Techniques or Neural Network Techniques. We aim to increase accuracy and computation of the algorithms so that brain tumors can be detected correctly on early stages to help doctors.In the rest of the paper we will explain some of the most used and successful algorithms used for tumor segmentation,we will explain some of the other studies done in this area and in the last chapter will give our comparison about algorithms and studies done so far.In this Project we want to detect brain tumor region/s using algorithms selected and after detecting tumor region/s we want to detect tumor type whether if it is cancerous or non-cancerous.
The aim of this report is to evaluate studies relating to the identification and diagnosis of brain tumors utilizing image processing and machines learning algorithm, and to determine most feasible methodologies for just the project.

  
### Examples of Segmentation Algorithms
**Thresholding:** Tresholding has been one of the images segmentation strategies which is widely utilized. This approach is acceptable for images of growing intensity levels. The image is divided specifically into various regions to use this form, depending on the intensity values [11 ].
Edge-based segmentation : Edge-based segmentation approaches segment an image based on fast changes through close-edge intensity[29 ]. The outcome is an image in binary form[11 ]. 

* * Region Growing Method: * * Region Growing Technique is among the most common form of segmentation. The technique begins with such a kernel pixel and raises the area by inserting threshold value-based adjacent pixel. Whenever an area's growth slows down, another seeds pixels is picked that does not relate to any area, as well as the cycle is repeated [14 ].Increasing area is halted if all pixel contribute to a certain area. For specific region-widening segmentation can be used for delineating thin basic structures like tumors and lesions[15][11 ].Reaches for area-growing leverage the interesting point is that close-up pixel have identical grey value. 
Begin with such a pixel (kernel) and instead slowly add different pixels 
1. Pick kernel pixel 
2. Test and attach any adjacent pixels to that of the area if they're close to the kernel 
3. Do step 2 for every one of the  updated pixels; quit if you can't add any more pixels[13 ].

The specific drawbacks to use that approach are-Manual intervention is often needed to pick the seeds level. EOLBREAK-Noise-sensitive for generating gaps and over-segmentation of isolated areas [16][11 ]. 
- The key conclusion of such a method that its picture amplitude is almost unchanged throughout areas.  
- To anti-smoothly changing areas (e.g. layered areas), that method would not operate.
- Further advanced methods are needed to enable for further practical differences in brightness attributable to shading[13].    
 
**Genetic Algorithm:** (GA) is a meta-heuristic algorithm which is inspired by natural selection. Genetic algorithms provide solutions to search and optimization and problems. These algorithms depend upon bio-inspired operators. These operators are crossover, mutation, and selection etc apart from defining the optimization function [36]. 
 
**Classifiers:**
- **KNN K-Nearest Neighbour (k-NN):**
 K-NN is the simplest technique that gives good classification accuracy [17][18]. The k-NN has greater accuracy and reliability for MRI results than most the mathematical classifiers but a slow run time[19]. The phases to section k-NN are:

  - **Step1:** Specify the  k value
  - **Step2:** Calculate the difference between all the instruction samples and the question instance
  - **Step3:** Filter the distance by the minimum distance kth
  - **Step4:** Assign the class of plurality to
  - **Step5:** Decide that category
  - **Step6:** Segment the abnormalities in the brain [11]
 

- **SVM (Support Vector Machine):** 
Instead of minimizing an objective function based on the training samples (such as mean square error), the SVM tries to minimize the constraint of the generalization mistake (i.e. the error produced by the learning machine on the test data not used during training).As a result, when applied to data outside the training set an SVM tends to perform well. SVM retains this benefit by concentrating on the most difficult to identify training cases. Some examples of "borderline" preparation are called support vectors.The SVM classifier is based on the hyperplane which maximizes the margin of separation between the two classes. The simple SVM takes a set of input data, and determines which of two possible classes forms the output for each given input, making it a non-probabilistic linear binary classifier. In addition to performing linear classification, SVMs can perform an effective non-linear classification using kernel trick, mapping their inputs into high-dimensional feature spaces implicitly.To maximize the margin between categories, the empirical risk and classification is managed using its kernel. There are many kernel functions such as linear, degree polynomial, and Radial Basis (RBF) function.  To maximize the margin between categories, the empirical risk and classification is managed using its kernel. There are many kernel functions such as linear, degree polynomial, and Radial Basis (RBF) function. [20].
SVM has two phases; a stage of training and testing. SVM trains itself by features that its learning algorithm is given as an input. SVM selects the right margins between two groups during training. Features are labelled with particular class according to class associative. Artificial neural network has a few problems with local minima and number of selected neurons for each question. To solve this problem, SVM does not occupy local minima and neuron selection overhead by introducing the concept of hyper planes[11 ].

   
**Clustering:**
A clustering is one of MRI's most effective segmentation techniques, where pixels are clustered into groups without prior information or preparation. That classifies pixels of the highest probability into the same class. Education in clustering technique is done using pixel characteristics with properties of each class [21][11].

- **K-Means:** K-means clustering algorithm is the simplest unsupervised learning algorithm able to solve the problem of clustering. The method followed is very easy for classifying a given set of data through a certain number of clusters. Centers are identified in K-means ' K, ' one for each cluster. Such clusters must be located far from each other. The next step is to take a point that belongs to a set of data and align it with the nearest centre.  The first phase is completed when no stage is pending, and early grouping is finished. The second step is to recalculate ' k ' new centroids as the resulting barycenter of the clusters from the previous step.  Since making ' K ' new centroids, there must be a new connection between the same data setpoints and the nearest new centre. A loop was formed. As a result of this process, the k centers are gradually changing their position until centers are no longer moving. Algorithmic steps for K-means clustering:
Let X = {x1, x2, x3, ....xn} be the set of data points and V = { v1, v2, v3, ....vc } be the set of centres.
-**Step1:** Select ' c ' Cluster Centers at random
-**Step2:** Calculate the distance between each Cluster and Data Point.
-**Step3:**.Assign the data point to the cluster center which has a minimum distance from the cluster center of all cluster centres.
-**Step4:** Recalculate the new cluster centre using
 where ‘Ci’ represents the number of data points in ith cluster.
-**Step5:** Recalculate the distance from each data point to newly acquired cluster centres.
-**Step6:**. But, if there are 2 highly overlapping data then k-means will not be able to resolve that there are 2 clusters [11].If no data point has been reassigned then stop again, otherwise repeat phase 3. K-means algorithm is simple, sturdy and easy to understand. It also performs better when data set is well isolated from one another. Nonetheless, if there are 2 strongly overlapping data then k-means can not address that there are 2 clusters[11 ].

  

- **Fuzzy C-Means:**   FCM clustering is an unmonitored method for the analysis of data. This algorithm assigns membership on the basis of distance between the cluster center and the data point to each data point corresponding to each cluster centre. The data point near the cluster center is more connected to the particular node. In general, the membership description for each data point should be equal to one [11].
Algorithmic measures for clustering the fuzzy C-means:
Let X = {x1, x2, x3, ....xn}be the set of data points and
V = { v1, v2, v3, ....vc}be the set of cluster centres.

  - **Step1:**  Select ' c ' Cluster Centers at random
   -**Step2:** Calculate the fuzzy ' μij ' membership using the equation
  ![rs2](https://user-images.githubusercontent.com/40786928/68040287-1878fe80-fcdf-11e9-89f3-cfff8054b4d6.png)  
  - **Step3:** Using ' vj ' to compute the fuzzy centers
  
  ![rs3](https://user-images.githubusercontent.com/40786928/68040294-1ca51c00-fcdf-11e9-890d-8618aeb68f97.png)  
  - **Step4:**  Repeat Step2 and Step3 until the minimum ‘J’ value is achieved or

  ![rs4](https://user-images.githubusercontent.com/40786928/68040303-2038a300-fcdf-11e9-81f0-8bfdb163b519.png) where;  
  ![rs5](https://user-images.githubusercontent.com/40786928/68040309-23cc2a00-fcdf-11e9-8bed-3eaa19132548.png)  
  ![rs5 2](https://user-images.githubusercontent.com/40786928/68040312-275fb100-fcdf-11e9-8b13-34f818c34ea8.png)
    
The algorithm's first loop determines membership values for cluster data points, and using these membership values, the second loop recalculates the cluster centres.The FCM algorithm provides the best result for overlapping data set and also performs better than the k-means algorithm. The data point can be a member of more than one cluster center here. FCM's biggest drawback is:
In all clusters, the sum of the membership value of a data point xi must be one but the outer points have more membership value. So, the algorithm has trouble handling outlier points.
The cluster centers tend to move towards the middle of all data points because of the presence of all group members[22 ]. This considers only the strength of the image while generating unsatisfactory results in noisy images.. A bunch of algorithms are proposed to make FCM stable and homogeneous against noise, but it is not yet perfect.


- **Adaptive Fuzzy Clustering:** : A modified version of regular FCM is the adaptive fuzzy clustering algorithm[22 ]. In this process the membership values are determined using equation:
![rs6](https://user-images.githubusercontent.com/40786928/68040581-a9e87080-fcdf-11e9-8fca-99b14000703d.png)
  
This algorithm is efficient in handling outlier points of data. This gives very low membership for outlier points compared with the FCM algorithm[22].


**Artificial Neural Network:** Segmentation based on Neural Network is completely different from traditional segmentation algorithms. In this, an image is transformed into a Neural Network at first. Where each Neuron stands for a pixel[24 ], the problem of image segmentation is thus translated into a problem of energy minimisation. With training sample collection, the neural network was trained to determine the relation and weights between nodes Segmentation of the neural network involves two important steps: extraction and image segmentation based on the neural network. FEature extraction is very important because it decides the input data of the neural network[25 ], first of all some features are extracted from the images so that they are appropriate for segmentation and then the neural network input .All of the features selected are composed of cluster boundary highly non-linear feature space. Neural segmentation based on a network has three basic characteristics:
Strong parallel efficiency and swift computing[24 ].
Improve the effects of segmentation when the data deviates from standard situation[24 ].
Reduced need for expert input during process of image segmentation. However there are other drawbacks to segmentation based on neural networks, such as:
 
Some kind of information regarding segmentation should be known in advance.
Neural network should be educated in advance using learning process[24 ].
Training cycles can be very long, and at the same time, overtraining should be avoided.
Artificial Neural Network can be divided into two groups, depending on the architecture:
Feed-Forward Network
Feed-Backward Network or Recurrent Network
The neurons are organized in layers in feed-forward network which have unidirectional connections between them. Feed forward networks only generate one set of values for output. It is known as a static network because the values of the output do not depend on previous values of output. The output values are generated using current input only. Sometimes called memoryless network feed forward network. The neurons are organized in layers in feedback network which have bidirectional connections between them. Feedback networks generate a set of values that are modified based on the fed outputs. Also known as a dynamic network is the feedback network, because the output values depend on the previous state values[11 ].


- **Back Propagation Algorithm:**Back Propagation algorithm [ 26 ] is used in feedforward layered ANN. This algorithm operates with continuous performance for the feed-forward networks. The neurons are arranged in layers in this network and transmit their signals in the direction toward. The induced errors are propagated in the backward direction. The network receives input by neurons in the input layer and the output of the network on an output layer is supplied by the neurons. The Network consists of one or more secret intermediate layers.Supervised learning is used in the Back Propagation Algorithm, i.e. the algorithm is given examples of both the input and the output to be measured. Failure is calculated between input and estimated output. The network is equipped with random weights and the weights are changed later in order to get the minimum error. If the error is minimal the network will be perfect. Through back propagation, each time an example is introduced the weights and thresholds are modified, so that the error slowly reduces.That is repeated until the error [ 11 ] does not shift. Based on feed forward neural networks, MR image segmentation relies heavily on the training set used for their supervised training.The training set is constructed by selecting feature vectors from a single MR image or an ensemble of MR images and represents the judgment of the human experts assigning labels to the feature vectors according to the tissues they represent[11][27].

**Hybrid Techniques:** Depending on the specific procedure, imaging modality, body area and other variables, methods for conducting segmentations vary greatly. There is currently no specific method of segmentation which can yield acceptable results for every medical image. Combining several segmentation techniques together to create a hybrid system can sometimes dramatically improve the performance and robustness of the segmentation compared to each individual unit.The hybrid segmentation approach integrates boundary and regional segmentation methods which amplify the strength but reduce the weakness of both approaches.[28]. 

![rs7](https://user-images.githubusercontent.com/40786928/68040692-e1efb380-fcdf-11e9-86e4-87807d597c27.png) [11]

### Related Literature
S. R. Telrandhe et al. [36] proposed brain tumor detection based on K-Means clustering algorithm that is unsupervised method based on neural network classifier. They used median filtering and morphological operation as preprocessing and it includes image filtering and skull masking. Preprocessed data was segmented with K-Means clustering and Object Labeling with Histogram of Oriented Gradients. In order to detect and classify brain tumor, Support Vector Machine (SVM) was used. Although K-Means clustering algorithm is easy to implement, accuracy is lower than expected. However, with the help of Object Labeling and SVM, detection of tumor can be easier and accuracy of classification can be raised.  

L. Zhao & K. Jia [37] achieved considerable brain tumor segmentation accuracy by designing a three-stream framework named as multiscale CNNs that combines multimodal features from T1, T1-enhanced, T2, and FLAIR MRI images. Their proposed CNNs architecture was built with three-pathway streams: one way with small input image size 12 * 12, one with middle input image size 28 * 28, and last one with large size 48 *48. They used 2D CNNs to reduce computation time. Their model took the class of the central input patch as prediction result and input patch of the network is 2D patches from four modalities that are T1, T1c, T2 and FLAIR. They obtained output accuracy of about 90% for some dataset. CNN gives better results compare to K-Means, but its computation time and complexity may occur some problems. In order to achieve high accuracy results with CNN, our dataset should be as large and homogeneous as possible.  

Random Forest approach, a solution for brain tumor detection, was discussed in [38]. These authors built forests of binary decision trees to avoid overfitting, using randomly chosen subsets of the training data, and randomly chosen subset of features for each tree. Histogram normalization, computed features and discarding missing data were used for preprocessing. They considered Dice score to compute accuracy. Initially the Dice score was 0.5339, however, they performed post-processing and it rose the Dice score to 0.8036. Their proposed methodology detects tumors of 2cm diameter. Creating binary decision trees and random forest is easy from the point of complexity. But, in order to reduce overfitting problem and increase accuracy, there should be lots of binary trees. In addition to that, with post-processing operation, computational time may be a problem.  

S. Huda et al. [39] proposed a globally optimized hybrid significant tumor feature selection algorithm that is combined with bagging and decision tree to identify oligodendrogliomas with the chemosensitive attribute and to minimize the effect of non-homogeneous or imbalanced data set. Their algorithm as called GANNIGMA (Globally Optimized Artificial Neural Network Input Gain Measurement Approximation) hybrid feature selection designed to find out significant features that help to create a simplified rule. Proposed hybrid approach integrated the knowledge about relationship between filter and wrapper approaches. This approach helped to provide a simplified decision rule and to obtain higher accuracy. Hybrid feature selection gives the highest accuracy results. However, it has the disadvantage of complexity, thus this may lead to difficulties at implementation steps. If there may occur a problem at some step of processing, stepping backward also causes wasting of time.  

Proposed work [33] is aimed to develop an automatic method for brain tumor segmentation based on glowworm swarm optimization based fuzzy c-means clustering (GSOFCM) and region growing technique. The proposed method consists of three stages:   
- Stage-1 is accelerating the FCM clustering for tissue segmentation process based on GSO.  
- In Stage-2, is an abnormal detection process that helps to check the results of GSOFCM method by fuzzy symmetric measure (FSM). 
- In Stage-3 is segment the tumor region from abnormal slices by region growing technique. GSO for selecting the initial centroids for the FCM method and segments the brain tissues such as background, gray matter (GM), white matter (WM), cerebrospinal fluid (CSF). Then abnormal detection process is done by FSM.   
- Finally, the region growing method is applied in abnormal slices to segment the tumor region.   
The experimental results show that the proposed method gives satisfied results for brain tumor segmentation. The computation time for tumor segmentation ranged from 1 to 2 minutes depending on the size of the dataset. The study results compared to other methods is in the table below: [33]  
![rs8](https://user-images.githubusercontent.com/40786928/68040837-3135e400-fce0-11e9-8798-a224b1410adb.png)  
The proposed method resulted better at accuracy compared to other methods except [34] method and has faster computation time.  

Proposed method [35] can not only localize the entire tumor region but can also accurately segment the intratumor structure. The proposed work was based on a cascaded deep learning convolutional neural network consisting of two subnetworks: (1) a tumor localization network (TLN) and (2) an intratumor classification network ITCN(IntraTumor Convolutional Network).The goal of the first subnetwork was to define the tumor region from an MRI slice. FCN-8s(Fully-Convolutional Network) is used for TLN.Then, the ITCN was used to label the defined tumor region into multiple subregions. Particularly, ITCN exploited a convolutional neural network (CNN) with deeper architecture and smaller kernel. The proposed approach was validated on multimodal brain tumor segmentation (BRATS 2015) datasets, which contain 220 high-grade glioma (HGG) and 54 low-grade glioma (LGG) cases. Dice similarity coefficient (DSC), positive predictive value (PPV), and sensitivity were used as evaluation metrics. Our experimental results indicated that our method could obtain the promising segmentation results and had a faster segmentation speed. More specifically, the proposed method obtained comparable and overall better DSC values (0.89, 0.77, and 0.80) on the combined (HGG + LGG) testing set, as compared to other methods [35].  

All Magnetic Resonance  Images (MRI) were normalized to 64x64 matrix of 10 mm slice thickness yielding a homogeneous element of 16 using Discrete Wavelet Transform (DWT) [40]. If demonstrates tumor, the neighboring 3 slices are analyzed to locate tumor margins and hence verify the prediction. If slices 6-7 and 11-12 were qualify is above , then all slices from 6-12 are considered segmentation. The left and the right sides of the brain are examined to determine if there is a tumor. They tested the algorithm with Principal Component Analysis (PCA) and without Principal Component Analysis (PCA), and found that there was no significant change in accuracy whereas the computation time increased increased significantly with its use.  

Magnetic Resonance Imaging downloaded from medical image repository are present .mha format files [41]. MATLAB is not deal with .mha format files. Then it is converted to .jpeg format. Applied  MR image Discrete Wavelet Transform (DWT) and Principal Component Analysis (PCA) technique for the extraction of features. After kernel Support Vector Machine classifier is built which is required for classifying images as normal or abnormal. This approach is a combination of DWT (Discrete Wavelet Transform) used for feature extraction, then the principal component analysis (PCA) for diminish the features and for the classification of MR images the Support Vector Machine has been used.  

They remove the background of FLAIR image using the T1-weighted map [42]. For initial segmentation used Fuzzy C-Means (FCM) algorithm on intensity features. Fuzzy C-Means (FCM) algorithm segments into pre-specified number of clusters. Fuzzy C-Means (FCM) described  the degree of similarity of one pixel each cluster. Compared the tumor region with T1-weighted and removed the mismatch regions. If slice does not contained any infarct region the they stopped the algorithm and declare slice is normal. This algorithm not take any prior assumption of shape and size of tumor regions. This frame work incorporate local as well as global information. This method incorporates additional information present in T1- weighted, which makes performance better in presence of artifacts and help to improves the boundaries.  

In this study [43], they using MR images of the brain, segmented brain tissues into normal tissues such as white matter, gray matter, cerebrospinal fluid , and tumor-infected tissues. They used preprocessing to improve the signal-to-noise ratio and to eliminate the effect of unwanted noise. Furthermore, they used Berkeley wavelet transform. They compared 4 different methods. These methods 𝐾-Nearest Neighbors (K-NN), Support Vector Machine (SVM), ANFIS, Back Propagation. They found Support Vector Machine (SVM) algorithms accuracy highest than K Nearest Neighbors (K-NN), ANFIS and Back Propagation. In this paper they used 4 different methods. In the result of experiments, SVM has the highest rate of specify, sensitivity and accuracy rate. K-NN and Back Propagation has the lowest specificity rate.  

This work [44] aimed to prove that the consideration of the anatomical structure for the normal-abnormal classification will improve the result of the classification. The existing work shows that the feature vector, gray level co-occurrence matrix (GLCM) statistical features alongside Support Vector Machine (SVM) and Back Propagating Neural Network (BPNN) produce better results than other methods. Segmentation is done by using Multi Fractal. Then classification is done using  two techniques Adaboost Classifier and machine learning based Back Propagating Neural Network. In Adaboost classifier the tumor is classified using Intensity Features where as in BPNN, classification is done based on the tumor area. Comparing to Adaboost, MLBPNN has an  additional advantage of detecting whether the tumor is in early stage or in advanced stage. During this analyse process, the machine learning based Back Propagation Neural Network utilizes  30 sample images for making the tumour classification process.  
- Accuracy: Adaboost: 67.15 / MLBPNN: 93.3  
- Sensitivity: Adaboost: 68.18 / MLBPNN: 71.42  
- Specifity: Adaboost: 53.04 / MLBPNN: 88.88  

Comparing to Adaboost, MLBPNN has an  additional advantage of detecting whether the tumor is in early stage or in 
advanced stage.  

In this work [45], they proposed a model that includes the template-based K means and improved fuzzy C means (TKFCM) algorithm for detecting human brain tumors. In this proposed algorithm, firstly, the template-based K-means algorithm is used to initialize segmentation significantly through the perfect selection  of a template, based on gray-level intensity of image; secondly, the updated membership is determined by the distances from cluster centroid to cluster data points using the fuzzy C-means(FCM) algorithm while it contacts its best result, the improved FCM clustering algorithm is used for detecting tumor position by updating membership function that is obtained based on the different features of tumor image including Contrast, Energy, Dissimilarity, Homogeneity, Entropy, and Correlation. Simulation results show that the proposed algorithm achieves better detection of abnormal and normal tissues in the human brain under small detachment of gray-level intensity.
When they compare TKFCM with other algorithms, 
- Sensitivity: TKFCM  97.43% | Thresholding 76.9% | ANN9 5.5%  
- Computation time: Tresholding 3 min | TKFCM 40-50 s  
- TKFCM know 38 abnormal image correctly in 40 data image.  
  
Improved Fuzzy C-Means Algorithm gets better results with template based K-Means Algorithm when we compare them with other algorithms.  

This work [46] describes the method of MRI brain image segmentation using Hierarchical self organizing map (Hsom). In this work they improve segmentation method consisting of two  phases. In the first phase, the MRI brain image is acquired from patients’ database, In that film, artifact and noise are removed  after that HSom is applied for image segmentation. The HSom is the extension of the conventional self organizing map used to classify the image row by row. In this lowest level of weight vector, a higher value of tumor pixels, computation speed is  achieved by the HSom with vector quantization. They calculated the number of tumor cells of different neighborhood pixel of 3 × 3, 5 × 5, 7 × 7, 9 × 9, 11 × 11 windows. Execution time of them is 13.76 in 795 number of segmented pixel when winning neuron 209, which makes this tool better than other segmentation tools. The target area is segmented and the evaluation of this tool from the doctor, whom the project is cooperated with, is positive and this tool helps the doctors in diagnosis, the treatment plan making and state of the tumor monitoring.  

Twenty state-of-the tumor segmentation algorithms were applied to a set of 65 multi-contrast MR scans of low- and
high-grade glioma patients and to 65 comparable scans generated using tumor image simulation software [47]. (BRATS) Different algorithms worked best for different sub-regions (reaching performance comparable to human inter-rater variability), but that no single algorithm ranked in the top for all sub-regions simultaneously. In whole tumor sensivity and specificity is better in Zahao method than other methods, but performance of Bauer is better than others. This benchmark cannot answer the question of what algorithm is overall “best” for glioma segmentation. They found that no single algorithm among the ones tested ranked in the top five for all three subtasks. Hamamci and Geremia performed comparably in the “off-site” and the “on-site” challenges, while the other algorithms performed significantly better in the “off-site” test than in the previous “on-site” evaluation. No single method performed best for all tumor regions considered. Their performance and sensitivity is changed from side to side.  

### Comparisons and Conclusions  
-Side detection methods require a compromise between accuracy detection and sensitivity to the noise. If the detection accuracy level is too high, noise may lead to false edges making the outline of images incorrect and if the degree of noise tolerance is too excessive[24 ], some parts of the outline of the image may become undetected and the location of the objects may be mistaken. Therefore, edge detection algorithms are suitable for simple and noise-free images, and often generate missing edges or additional edges on complex and noisy images.[30][11].
The region-based segmentation algorithms are relatively simple and more resistant to noise compared to the edge detection method [24].Edge-based methods divide an image based on rapid changes in intensity close to edges while area-based methods such as region production, watershed and snakes divide an image into regions similar to a collection of predefined criteria[11 ].

-In region-widening methodologies are not standard methods for validating segmentation; the main problem is the consistency of the tumor boundary segmentation. Such approaches are perfect for tumor homogeneity but not for tumor heterogeneity [ 31 ].

-Classification-based segmentation algorithms (K-NN, SVM, Bayers) accurately tumor segments and yield good results for large data set, but undesirable behaviors can occur where a class is under-represented in the training data[31 ].

-Clustering algorithms (K-means, Fuzzy, Hierarchical clustering) work very quick, fast and produce good results for non-noise images but for noise images it results in serious segmentation inaccuracies[31 ]. This can be achieved by using precise pre-processing algorithms (filtering, masking of the skull) before segmentation.

-Neural networks perform no better in the field of noise and no need to presume any fundamental allocation of data, but the greatest drawback is the learning process[31 ].

-BPN (Back Propogation Neural Network) node-increasing classifier provides fast and accurate classification that can be used effectively to segment high-precision MRI brain images, and the log sigmoid function is the best activation mechanism for medical image recognition applications[32 ].

-SVM can rank the brain image more accurately as normal or abnormal than the neural network SOM (Self-organizing maps)[32].

-Hybrid approaches are concluded to be better than using only one method. For Hybrid Segmentation BPN Neural network, SVM, Fuzzy, K-means can be used.


### References  
[1] Kekre, H. B., Tanuja K. Sarode., Saylee M. Gharge (2009):"Detection and Demarcation of Tumor using Vector Quantization in MRI images", IJEST, Vol: 1, No: 2, pp: 59-66.  
[2] MRI Basics- https://my-ms.org/mri_basics.htm  
[3] T. Kalaiselvi, P. Nagaraja, “Brain Tumor Segmentation from MRI scans through Bit-plane Slicing and Clustering Techniques”, In the Proceedings of the 2015 National Conference on Recent Advances in Computer Science and Applications (NCRACSA2015), Gandhigram, India, pp.89-94, 2015.  
[4] B. Menze, A. Jakab , S. Bauer, J.K. Cramer, K. Farahani K, “The Multimodal Brain Tumor Image Segmentation Benchmark (BRATS)”. IEEE Transactions on Medidal Imaging, Vol. 34, pp.1993-2024, 2015  
[5] S.V. Aswathy, G. Glan Deva Dhas and S.S. Kumar, “A Survey on Detection of brain tumor from MRI brain images”, IEEE International Conference on control, Instrumentation, Communication and computational technologies (ICCICCT), 2014.  
[6] Luxit Kapoor and Sanjeev Thakur, “A survey on brain tumor detection using image processing techniques”, IEEE international conference on cloud computing, data science, and engineering confluence, pp. 582-585, 2017.  
[7] Rajesh C.Patel and A. S. Bhalchandra, “Brain tumor extraction from MR Images using Matlab”, International Journal of electronic communication and soft computing science and engineering, vol. 2 no. 1, 2012.  
[8] J. Sleva Kumar, A. Lekshmi and T. Arivoli, ”Brain tumor segmentation and its area calculation in brain MR Images using K means clustering and fuzzy C means algorithm”, IEEE international conference on advances in engineering science and management (ICAESM), 2012.  
[9] M. N. Wu, C.C Lin and C.C. Chang, “Brain tumor detection using color-based K means clustering segmentation”, Third International conference on intelligent information hiding and multimedia signal processing (IIH-MSP), 2007.  
[10] N.N Gopal and M. Karnal, Diagnose brain tumor through MRI using image processing clustering algorithms such as fussy C means along with intelligent optimization techniques”, IEEE International conference on computational intelligence and computing research, 2010  
[11] MRI BRAIN IMAGES SEGMENTATION TECHNIQUES – A REVİEW, D.SELVARAJ Department of ECE, Sathyabama University, Chennai, Tamilnadu, India R.DHANASEKARAN, Syed Ammal Engineering College, Ramanathapuram, Tamilnadu, India, D.Selvaraj et.al / Indian Journal of Computer Science and Engineering (IJCSE), Vol. 4 No.5 Oct-Nov 2013  
[12] TCIA(The Cancer Imaging Archieve) website - https://www.cancerimagingarchive.net/  
[13] https://www.cse.unr.edu/~bebis/CS791E/Notes/RegionGrowing.pdf  
[14] Mancas, M., Gosselin, B., Macq, B(2005): “Segmentation using a Region Growing Thresholding,” Proceedings of the Electronic imaging Conference of the International society for optical imaging (SPIE/EI 2005), San Jose.  
[15] Dzung L.Pharm, Chenyang Xu, Jerry L.Prince (1998): “A Survey of Current Methods in Medical Image Segmentation,” Technical Report JHU / ECE 99-01, Department of Electrical and Computer Engineering.  
[16] Brinkmann, B.H., Manduca, A., Robb, R.A(1998): “Optimized homomorphic unsharp masking for MR grayscale inhomogeneity correction,” IEEE T. Med. Imag., 17:161–171.  
[17] Warfield, S.,  Duda, (2001): “K-Nearest Neighbour Classification”.  
[18] El-Sayed, A.,  El-Dahshan, Abdel-Badeeh, M. S.  Tamer, H. Y (2010): “A Hybrid Technique for Automatic MRI Brain Images Classification”, digital Signal Processing, Vol. 20, Issue 2, March 2010, pp. 433-441.  
[19] Clarke, L. P., Velthuizen, R. P., Phuphanich, S., Schellenberg, J. D., Arrington, J. A. Silbiger, M (1993): “MRI: Stability of Three Supervised Segmentation Techniques”, Magnetic Resonance Imaging, 11: pp. 95-106, 1993.  
[20] Zhang, K., CAO, H.X., Yan, H (2006): “Application of support vector machines on network abnormal intrusion detection”, Application Research of Computers, Vol.5, pp.98-100.  
[21] Pham, D., Xu, C. Prince, L. (2000):“Current methods in medical image segmentation”, Annual review of Biomedical Engineering, PP. 315-337.  
[22] Cox, E.,(2005): “ Fuzzy Modeling and Genetic Algorithms for Data mining and Exploration,” Elsevier, 2005  
[23] Hall, L.O., Bensaid, A.M., Clarke, L.P., Velthuizen, R.P., Silbiger, M.S., Bezdek. J (1992): “A comparison of neural network and fuzzy clustering techniques in segmenting magnetic resonance images of the brain,” IEEE Trans Neural Network, Vol.3, pp.672–682    
[24] Kang, W.X., Yang, Q.Q., Liang, R.R (2009): “The Comparative Research on Image Segmentation Algorithms”, IEEE Conference on ETCS, pp. 703-707.  
[25] Zhu, C., Ni, C., Li, Y., Gu, G (2009): “General Tendencies in Segmentation of Medical Ultrasound Images”, International Conference on ICICSE, pp. 113-117.  
[26] Rumelhard, D., Mcclelland, J,(1986): “Parallel Distributed Processing”, MIT Press, Cambridge, Mass.  
[27] Jabbar, N., Mehrotra, M (2008): “Application of fuzzy neural network for image tumor description,” Proc. of World Academy of Science, Engineering and Technology; 34:575-77.  
[28] Chapter 1 Hybrid Segmentation Methods -https://academiccommons.columbia.edu/doi/10.7916/D8D226WB/download  
[29] Gonzalez, Rafael C., Richard E.Woods (2007): “Digital Image Processing”, Pearson Education., 3rd Edition.  
[30] Varshney, S. S., Rajpal, N., Purwar, R (2009): “Comparative Study of Image Segmentation Techniques and Object Matching using Segmentation”, Proceeding of International Conference on Methods and Models in Computer Science, pp. 1-6.  
[31] A Review on Automated Brain Tumor Detection and Segmentation from MRI of Brain, Sudipta Roy, Sanjay Nag, Indra Kanta Maitra, Samir Kumar Bandyopadhyay, 2013  
[32] A REVIEW ON CURRENT MRI BRAIN TISSUE SEGMENTATION, FEATURE EXTRACTION AND CLASSIFICATION TECHNIQUES, D. SELVARAJ, R. DHANASEKARAN,2013  
[33] Brain Tumor Segmentation from MRI Head Scans through GSO based FCM Clustering and Region Growing Technique, P.Nagaraja1, T.Kalaiselvi, P.Sriramakrishnan, JCSE,Vol-6, Special Issue-4, May 2018  
[35] Automatic Semantic Segmentation of Brain Gliomas from MRI Images Using a Deep Cascaded Neural Network,Cui S,Mao L,Jiang JLiu C, Xiong S,J Healthc Eng, 2018 Mar  
[36] S. R. Telrandhe, A. Pimpalkar, A. Kendhe (2016). Detection of Brain Tumor from MRI images by using Segmentation & SVM.    
[37] L. Zhao, K. Jia (2016). Multiscale CNNs for Brain Tumor Segmentation and Diagnosis.    
[38] Z. Kap´as,  L. Lefkovits, L. Szil´agyi (2016). Automatic Detection and Segmentation of Brain Tumor Using Random Forest Approach.    
[39] S. Huda, J. Yearwood, H. F. Jelinek, M. M. Hassan, G. Fortino (2016). A Hybrid Feature Selection With Ensemble Classification for Imbalanced Healthcare Data: A Case Study for Brain Tumor Diagnosis.   
[40] T. Gupta, P. Manocha, T. Gandhi, R. Gupta, B. Panigrahi (2017). Tumor Classification   and   Segmentation of MR Brain Images  
[41] S. Kumar, C. Dabas, S. Godara (2017). Classification of Brain MRI Tumor Images: A Hybrid Approach.  
[42] C. Rao, P. Naganjaneyulu, K. Prasad (2017). Brain Tumor Detection and Segmentation Using Conditional Random Field  
[43] N. Bahadure, A. Ray, H. Thethi (2017). Image Analysis for MRI Based Brain Tumor Detection and Feature Extraction Using Biologically Inspired BWT and SVM  
[44] P.M. Shakeel, T.E. El. Tobely, G. Manogaran, H. Al-Feel (2019). Neural Network Based Brain Tumor Detection Using Wireless Infrared Imaging Sensor.                                                                                         
[45] M.S.Alam, Md Mahbubur Rahman, Mohammad Amazad Hossain, Md Khairul Islam, Kazi Mowdud Ahmed, Khandaker Takdir Ahmed, Bikash Chandra Singh, Md Sipon Miah (2019). Automatic Human Brain Tumor Detection in MRI Image Using Template-Based K Means and Improved Fuzzy C Means Clustering Algorithm .                                                                  
[46] T. Logeswari, M. Karnan (2019). An Improved Implementation of Brain Tumor Detection Using Segmentation Based on Soft Computing.
[47] Mukambika P. S., Uma Rani K. IRJET. Segmentation and Classification of MRI Brain Tumor
[48] Mamidi Srujana , Mudadla Chandini  , Ijjirythu Lavanya , R. Divyakanthi. Tumor Identification in Brain MRI Images Using Fuzzy-C-Means Algorithm





