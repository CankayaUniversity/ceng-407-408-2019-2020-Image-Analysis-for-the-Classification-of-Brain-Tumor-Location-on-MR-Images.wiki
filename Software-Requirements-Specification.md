## **1. Introduction**
###  **I.** Purpose

Purpose of this document is to present,describe and give detail about the project planned to develop a method that detects brain tumor from MR Images.During the past few years, brain tumor segmentation in Magnetic Resonance Imaging (MRI) has become an emergent research area in the field of medical imaging systems. Accurate detection of brain tumor plays a vital role in the diagnosis of brain cancer. Our project aims to develop a program which analyses the Magnetic Resonance Images of the patient under consideration and recognizes the tumor by using image processing and detects the location of tumor. By using this method, patients can get information about their results much more early. Research students, professors , teachers and all kind of people that wants to do exploration about ımage processing segmentation,artificial itelligence neural networks can get benefits from this document.

###   **II.** Scope of the system
This system involves determining the location and type of tumor in MRI images.  The algorithms used today are not sufficient enough, we aim to improve the algorithms used within the scope of this project by combining them. Combining more than one image processing is called Hybrid Method. We intend to use Hybrid Method to detect whether or not brain tumor exists in MR Image and to detect brain tumor region. If the algorithm shows the tumor region properly, we plan to use another Hybrid method to detect tumor type. We want to show whether the tumor is cancerous or not. This way, the doctors will have second hand verification system. The method is planned to develop and work in both Linux and Windows.The proposed method's stages are: preprocessing, enhancement and segmentation. Preprocessing methods will reduce noise will make te image and tumor area more readable. Enhancement algorithms will make the MR Image to be more usefull for higher-level algorithms which are segmentation algorithms. Segmentation algorithms will detect tumor region area and will highlight the tumor region area.If detection of tumor area is sucessfull as planned, the method will pass to second part and detect tumor type as cancerous or not. The second part of the project is optional.  This proposed method/system will help the doctors in diagnosing brain tumors, and help the patients start early medication. In addition, since the user interface of the applications used in tumor detection is not useful enough, we aim to develop a web-based application with user friendly interface. As a result of this project, doctors can get faster and more precise results and thus improve the quality of patient’s life with early diagnosis.

###   **III.** Objectives and success criteria of the project
Objective of the Project is to improve the algorithms used in tumor diagnosis in MRI images and the interface of applications used in this field. Studies will be done with selected algorithms in the literature review. The first study will measure the speed and accuracy rates of selected algorithms before and after development and combination of the algorithms, with 100 data sets in the beginning. If we become successful detecting the tumor region, we will increase the data set, else we will try another combination of algorithms to pass the currently used algorithms speed and accuracy. In each new data set, we will use developed algorithms and record its result in two categories as speed and accuracy to compare them with other combination of algorithms and their results. These results will be our success criteria in this project. After the development of the algorithm, we provide a web-based application with user friendly interface that is different than the currently used apps which has complexity. By using implemented web based application user can see:

•	Patient's information

•	MR Images of the patient's, and its results (If algorithms are able to detect a tumor in the Magnetic Resonance Image, it will show its location, size and type.)




###   **IV.** Definitions, acronyms, and abbreviations
Important terms and concepts are listed here.                                                                             
Sign Up: User registers a system. In the meantime, two step verification is used.            
Log In: User logs in to the application.                                                                                  
Main Page: Shows Log In and Sign Up. Just for displaying recipes

###   **V.** References
http://docwiki.embarcadero.com/RADStudio/Rio/en/Help_on_Help#Developer_Support_Services_and_Web_Site

http://docwiki.embarcadero.com/RADStudio/Rio/en/Finding_information_(IDE_Tutorial)#Web-based_Product_Information
###   **VI.** Overview
In the rest of the paper we gave more information about the general factors that affect the product and its requirements and then we gave detail about these requirements and the technical terms of the project such as functional and non-functional requirements

## **2. Overall Description**
###   **I.** Product Perspective:
Proposed method is for Brain Tumor MR Images. In the project we used already developed algorithms and used them as hybrid algorithm, this way algorithms will be more accurate and planned to work faster. The developed method will firstly use preprocessing algorithms ; noise removal, skull removal and filtering, than we will use enhancement and segmentation algorithms to detect the tumor region. If detecting the tumor region becomes successful the proposed method will use another hybrid segmentation algorithm to detect if the tumor detected if cancerous or non-cancerous. These segmentation, pre-processing algorithms are algorithms of Image Processing branch. This proposed method will help doctors detecting brain tumors at early stages and play a role as secondary confirmation element.
###   **II.** Development Methodology:
For this project we will use Python and Opencv. We will code in VisualStudioCode and Jupyter environments. These environments works best with Python and Opencv. We will use ımage processing algorithms for this project. We will firstly get datasets from TCIA and Brats website(data acquisition).Firstly we will use pre-processing algorithms to the images to reduce noise. The pre-processing algorithms planned to use are tresholding and median filter, skull masking filter. Then we will use segmentation algorithms. Segmentation algorithms planned to use are: K-means, Fuzzy, SVM and Neural Network. If detecting tumor region using segmentation algorithms becomes successful we plan to use other segmentation algorithms to detect if the tumor is cancerous or not. We will develop the algorithms both on Linus and Windows so that the code can be portable for different operating systems. Users that going to use this method should have pre-knowledge about brain tumor and should have access to it. The only users that should have access to method platform should be doctors and nurses. Also doctors/nurses should not share the information except their patients as doctor-patient policy required.
### **III.** User Characteristics:
User should have pre-knowledge about the structure and medical response of brain organ

User should be doctor or a nurse or should have access to the system.

User should only share the information with the patient.

User should input only Brain MR Images to the system.
### **IV.** Constraints:
The system only accepts Brain MR Images, if another image is given the system gives an error and does not works correctly.
### **V.** Risks:
The developed system may not find the tumor region %100 accurately and computation time may not be fast enough as planned.

### **VI.** Assumptions:
The doctor puts MR Image of his/her patient into the system. The system runs the method in the right order :pre-processing, enhancement and segmentation. After executing the method, the system finds the existing tumor region properly in less than a minute. The system labels the tumor region as cancerous. The doctor examines the Image. Doctor contact the patient and starts the treatment.

## **3. Current System**


In the implementation of the algorithms, we will use Python and Opencv. We will use VisualStudioCode and Jupyter editors.
In the web-based application we will use PHP, SQL Databases and HTML, CSS, JAVASCRIPT web-design programs.
We aim to make the website visually appealing, we plan  to make it look more enjoyable and easy to use for the users.


## **4. Proposed System**


###   **I.** Overview
###   **II.** Functional requirements
•	The input images should only be Brain MR Images.Inputting another organ MRI except brain MRI or inputting CT instead of MR Images will cause the algorithm to detect wrong regions or give an error.

•	If there is no tumor in the MR Image the method should give no label or region result to the image.

•	The information tabs should be easily readable and accurate.

•	The system should inform the tumor area as cancerous or non-cancerous.

In the web-based application:

User cannot access patient's information without logging into the system.
Users can get detail information about tumor size and its type by clicking the detail sections.
.
.
.
.

###   **III.** Nonfunctional requirements
*  Users should be able to logout of the system anytime they want.
*  We will use PHP,HTML,CSS,JAVASCRIPT and Visual Studio framework in the web based application and Python and Opencv.
*  All the information of the user will be saved in database and will be available to only that user.

*  After inputting the image, the result of the developed method that shows brain tumor region should take less than a minute.
* 	The method should always follow the sequence developed: pre-processing, enhancement, segmentation.

* 	The algorithm code should be portable. Using the algorithm in different operating system platforms should not cause any problems.

* 	The accuracy of the developed method should be atleast %98
 ###   **a.** **Usability**
* Every user should be able to have different ID's based on their email address or user name.
* System will provide status messages to help user.
* User should be able to see all his/her patients’ information.
* The system interface should look appealing to eye,  not be disturbing. The system should be easily readable and understandable

###    **b.** **Reliability**
* Components of the project code will be tested alongside the implementation phase to ensure that they are functional.
* The website will be tested with different user to ensure it has not got complexity.

###    **c.** **Performance**
* Register users current patient's results and MR images will be save in the database.
* The website should have simple interface to be understandable to users.

###    **d.** **Supportability**
* The application must be run on web application.

###    **e.** **Implementation**
*We will use PHP, HTML, CSS, JAVASCRIPT and Visual Studio framework in the web based application and Python and Opencv in addition to VisualStudioCode and Jupyter in the implementation phase of the algorithms.

###    **f.** Interface
*We will use CSS and HTML5 for designing master page.

###    **g.** **Packaging**
* Application packaging is a process of binding the relevant files and components to build a customized application for a customer.

###    **h.** **Legal**
* The project will be active after taking the copyright.

###    **ı.** **Portability**
The system should be usable in both Linus and Windows.


###   **IV.** System models
## **Use Case:**
The following figure shows the use case diagram for the end users using the developed method. The most common users going to use the method will be doctors. This use case diagram shows the steps doctors can perform.
Detecting Cancerous Tumor Region Use Case Diagram:
![pic1](https://user-images.githubusercontent.com/40786928/69405784-a0b45780-0d11-11ea-8cd5-e8426c6d7300.png)


**Brief Description Of Use Case Diagram:**


If a patient is suspected with a brain tumor and a brain MR Image of the patient is taken. Doctors can input the achieved MR Image into the system and run the algorithm developed from this project. After some time, the result of the algorithms and segmentation will be showed in the screen, this way doctor can have a pre-knowledge before doing diagnoses to the image, the developed methods can help and reduce time for doctor’s diagnoses. If there is no tumor found from the algorithms the screen won’t show any tumor area. If there is a tumor found from the algorithm; the screen will show the region of the tumor and identify it as non-cancerous or cancerous. The doctor will give the patient his/her result of the MR Image.

![pic2](https://user-images.githubusercontent.com/40786928/69405791-a3af4800-0d11-11ea-9ea0-c31dca37674b.png)

## **State Chart Diagram**
State Chart of developed method:
![pic1](https://user-images.githubusercontent.com/40786928/69406663-9f842a00-0d13-11ea-89b5-e57a26d666b9.png)


Flow chart is planned to be closer to this example:

![ftuftf](https://user-images.githubusercontent.com/40786928/69438601-615c2a00-0d56-11ea-98cc-b5997a25cf55.png)



## **5. Glossary**
* **abstraction**: The classification of phenomena into concepts. See also modeling.

* **bug**: See fault.

* **end user**: A role of the people who will use the delivered system.

* **exit condition**: A condition that are satisfied after the completion of a use case.


***
