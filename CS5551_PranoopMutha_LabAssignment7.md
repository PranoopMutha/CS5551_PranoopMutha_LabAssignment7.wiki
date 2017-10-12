### **Ionic Application with Cordova Plugin Extension**

This assignment is an extension to the previous Ionic based lab assignment. In the previous lab, I have used the mash-
up of GoogleKnowledgeSearch API and the SpeechToText API.In this assignment I have used:

* One Cordova Plugin.I used Splash plugin over here.
* Yslow to analyze the performance of all the HTML pages.
* Finally , deployed the application to the android device.


**<p>Splash Plugin:**
The splash plugin is a graphical control element consisting a window containing an image or a logo or the current version of the software. It usually appears when a program or an application is loading. In a nutshell, it notifies the user that the app is loading, please wait. In this application, when we click the application we get the below screen before entering the Home Page. </p>

> ## `Splash Plugin Screen:`
<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment7/blob/master/Documentation/splash%20screen.png">

<p>When we run the Home page, we will be seeing the Google Knowledge Services and Speech to Text Translate options.<p> 

<p>When we click on the button beside Knowledge Services, it will be directed to KnowledgeServices Home Page. There we will be having a text box to enter the search parameter. What actually happens here is that once we enter any text, it picks the top 15 picks from Google Knowledge Graph Search for the particular term and displays them on the screen. </p>

<p>And coming to the 2nd API, we have a button to click on the Home Page beside Speech to Text. Once you click on that button, it gets directed to the Speech To Translate Home Page. Then we find a record button on the top left of the page. We click the button and then spell out some words. Then it recognizes our voice and then outputs the text in the text area below. We also have an option of changing the language and Country also from the drop downs placed below.</p>

## `1. Home Page`
<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment6/blob/master/Documentation/HomePage.png">

## `2. GoogleKnowledge Services Home Page`
<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment6/blob/master/Documentation/GoogleKnowledgeGraphSearch.png">


## `3. GoogleKnowledge Search API Examples:`
a) <img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment6/blob/master/Documentation/GKG1.png">

b) <img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment6/blob/master/Documentation/GKG2.png">

c) <img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment6/blob/master/Documentation/GKG3.png">

## `4. Speech to Text Home Page:`
<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment6/blob/master/Documentation/STTHome.png">

## `5. Speech to Text Example:`
<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment6/blob/master/Documentation/STT1.png">


****<p>Ionic Implementation:</p>****

## `Speech to Text Home Page:`
<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment6/blob/master/Documentation/p2.PNG">

## `Speech to Text Example:`
<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment6/blob/master/Documentation/p5.png">

## `Google Knowledge Graph Home Page:`
<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment6/blob/master/Documentation/p3.PNG">

## `Google Knowledge Graph Example:`
<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment6/blob/master/Documentation/p4.PNG">



****<p>Mobile Implementation:</p>****
## `Google Knowledge Graph Home Page:`
<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment7/blob/master/Documentation/GoogleKnowledgeGraphSearchMobile.png">

## `Google Knowledge Graph Example:`
<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment7/blob/master/Documentation/GKS%20example.png">

## `Speech to Text Home Page:`
<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment7/blob/master/Documentation/speechtotext.png">

## `Speech to Text Example:`
<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment7/blob/master/Documentation/speechtotexteg.png">


****<p>YSlow Test:</p>****
The YSlow Test is used to analyze the performance of the HTML pages.

## `1. YSlow Home Page:`
<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment7/blob/master/Documentation/YSlowHomePage.png">

## `2. YSlow GoogleKnowlegeServices Page:`
<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment7/blob/master/Documentation/YSlowGoogleKnowServices.png">

## `3. YSlow Speech To Text Page:`
<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment7/blob/master/Documentation/YSlowSpeechToText.png">
