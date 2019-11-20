## **1. Introduction**
###  **I.** Purpose of the system

During the past few years, brain tumor segmentation in Magnetic Resonance Imaging (MRI) has become an emergent research area in the field of medical imaging system. Accurate detection of brain tumor plays a vital role in the diagnosis of tumor.
Our project aims to develop a program which analyses the Magnetic Resonance Images of patient under consideration and recognizes the tumor by using image processing and detects the location of tumor. With using this program, patients can get information about their MRI and disease.

###   **II.** Scope of the system
This system involves determining the location and type of tumor in MRI images. The algorithms used today are not sufficient in terms of speed and accuracy, we aim to improve the algorithms used within the scope of this project by combining them. In addition, since the user interface of the applications used in tumor detection is not useful enough, we aim to developing a web-based application with user friendly interface. As a result of this project, doctors can get faster and more precise results and thus improve the quality of life of patients with early diagnosis.

###   **III.** Objectives and success criteria of the project
Objective of the project, improve the algorithms used in tumor diagnosis in MRI images and the interface of applications used in this field. Studies will be done with selected algorithms in the literature review. The first study will measure the speed and accuracy rates of selected algorithms before and after development and combination of the algorithms, with 100 data sets. If we get success we will increase the data set, else we will try another combination of algorithms to pass the currently used algorithms speed and accuracy. In each new data set, we use developed algorithms and record its result in two categories as speed and accuracy to compare them with other combination of algorithms and their results. These results will be our success criteria in this project. After the development of the algorithm, we provide a web-based application with user friendly interface, that is different than the currently used apps which has complexity. By using implemented web based application user can see:
* Patient's information
* MR Images of the patient's, and its result(If algorithms detect a tumor in the Magnetic Resonance Image it will show its location, size and type.)



###   **IV.** Definitions, acronyms, and abbreviations
Important terms and concepts are listed here.
### Sign Up
User registers a system. In the meantime, two step verification is used.
### Log In
User logs in to the application.
### Main Page
Shows Log In and Sign Up. Just for displaying recipes
###   **V.** References
http://docwiki.embarcadero.com/RADStudio/Rio/en/Help_on_Help#Developer_Support_Services_and_Web_Site

http://docwiki.embarcadero.com/RADStudio/Rio/en/Finding_information_(IDE_Tutorial)#Web-based_Product_Information
###   **VI.** Overview


## **2. Current System**

In the implementation of the algorithms, we will used Phyton and Opencv in addition to VisualStudio Code and Jupyter.
In the web-based application we will used PHP,SQL Databases and HTML,CSS,JAVASCRIPT web-design programmes.
We aim to use more visuallity to the website to make it look more enjoyable and easy to use for the users.


## **3. Proposed System**


###   **I.** Overview
###   **II.** Functional requirements
User can not Access second level lessons and questions until user finishes st level and so on.
User has to finish reading first level lectures to solve first level questions. 
User has to finish solving 1st level questions to enter 2nd level lectures.
So on.
User can not get certificate until user finishes solving last level questions.

###   **III.** Non functional requirements
 Users should be able to logout of the system anytime they want.The last level users were in before they left will be stored in database,so that the next time users login they can continue from the level they were in.The users will be able to logout while answering questions and continue were they were before they left.When users take quizzes,if they dont click register button the answers wont be saved.
We will use ASP.NET frameworkand C#,HTML,CSS,JAVASCRIPT and Visual Studio framework.
All the infomation of the user will be saved in database and will be available to only that user.
 ###   **a.** **Usability**
* Every user should be able to have different pages and ID's based on their email address or user name.
* In every level system should provide a quiz questions and the questions selected from question pool.
* System will provide status messages to help user.
* User should be able to see their score.
 
###    **b.** **Reliability**
* Components of the project code will be tested alongside the implementation phase to ensure that they are functional.
* The website will be tested with different user to ensure it is working.
###    **c.** **Performance**
* Register users current level and taken courses and their grade will save in the database.
* The website should be tidy to be understandable to users.
###    **d.** **Supportability**
* The application must be run on web application.
###    **e.** **Implementation**
* Project will be implemented in C#, using asp.net and MSsql database.
###    **f.** Interface
*We will use CSS and HTML5 for designing master page.
###    **g.** **Packaging**
* Application packaging is a process of binding the relevant files and components to build a customized application for a customer.
###    **h.** **Legal**
* The project will be active after taking the copyright
###   **IV.** System models
   **a.** **Scenarios**


  * **c.** **Object model**


Sequence Diagram:



## **4. Glossary**
* **abstraction**: The classification of phenomena into concepts. See also modeling.

* **actor**: External entity that needs to exchange information with the system. An actor can represent either a user role or another system.

* **bug**: See fault.

* **end user**: A role of the people who will use the delivered system.

* **exit condition**: A condition that are satisfied after the completion of a use case.




***
