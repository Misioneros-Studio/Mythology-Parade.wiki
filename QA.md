# QA Plan
Misionero’s studios will use a cyclic process to test and control the quality of every feature and development of the game Mythologic Parade, this will consist of the following stages:

![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/QA%20Plan/Cycles.PNG)

### 1. "Qualty" requirements
For every task done in our team we have our own system of delivery to ensure all tasks and new features do not break the game and that way avoid further problems.

The way to accomplish this is using the same protocol for every task or feature done before its uploaded to github an added definitively in the game, the member who did the task will have to tag it with a specific state to let know the rest of the team that this task is waiting for approval and it will  be revised by specific members of the team to be accepted and finally added in game.

It could seem a slow process but it will speed up the process when working in small teams for every part of the game cause they will ensure their own task does not crush the game and the other teams will focus in their tasks only and at the same time we will save time by avoiding a lot of errors.  

This quality requirements are explained in the following section: Milestone Delivery Protocol.


### 2. Test Plan:

The plan created to testing the game will try to give us the more time as possible to develop the game and at the same time correct the possibles errors and bugs. So this workflow plan is defined the same for all the team to all be conscious of the progress of the game and the others teams work.

This test plan is shown in the following images:

### May 2020
![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/QA%20Plan/Calanedar1.PNG)
### June 2020
![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/QA%20Plan/Calendar2.PNG)

### 3. Test Design:
For the game developed by Misionero’s studios will use a mix of QA Department testing and UX testing in two differents stages of the Quality Testing process. 
We will focus on automated tests like Stress tests and Unit tests for code and design tasks mostly. The following stages are some we will be testing:

* Economy of the game balance.
* Displacement of units in game.
* Performance of the game code.
* Memory leaks.
* Mechanics and dynamics errors or bugs.
* IA performance.

Then the manual tests will be focused for art, UI and user experience tasks, tests like Interface tests, Hurístic tests, Cognitive tour tests, Mechanical tests, Sound tests, Smoke tests, Stress tests and Smoke tests.The following stages are some we will be testing:

* The game art looks complete and non-bothering.
* Sounds are correctly delivered to the user and does not desconcentrate the user.
* The UI is understanding and it has the most possible accessibility for the users.
* The aesthetics of the assets in game correspond it use.
* The gameplay presents a learning curve, tutorial or difficulty progression process.

This are some of the tests we will be doing and some features we already know that will need testing, although there are a lot of mechanics, tasks and features that will require a testing in the future of the game and these will be added at these list while their development.

For these tests we are going to use heurístics reports, cognitive tours documents, bug reports, delivery methods files and some software like visual studio, github and tiled. We are using a proactive and based on risks mix, where we’re trying to prevent errors with the delivery protocol and the correction of these bugs with the bugs report file. We have in mind to the deficit of automated testing tools so we have designed this previous documents.

### 4. Text Execution

Although we we’ll keep a constant process for testing the new features included during the development of the game with the Milestone Delivery Protocol we will have some time to implement the previous explained tests techniques. During this sections of time dedicated at testing the game will be the QA team who leads the process and will be divided in two specific plans of test: the Alpha and the Beta.

This will be the principals pillars of Alpha and Beta testing on Misionero’s Studios:
* Alpha testing will clear out most of the major bugs in the system while beta testing will try more like polishing the game.
*  Alpha testing is won’t open to the public while beta testing could involve the public.

This to releases will be intended to test the game in differents ways before the gold submission, you can see the Alpha and the Beta processes explained more detailed in the following section: Alpha and Beta testing.

### 5. Test/Bug Report
We have created an specific document to report possible bugs that we find in game during the testing processes. This document contains the following features: reviewer information, bug information, bug description, administrative information and added notes.

The Bug Report will ensure all bugs are well descriptive and avoid chaos at the time to correct them, this way will know rapidly who found the bug, where is the bug, what's about the bug and which team will be the one who is in charge to correct it.

This bug report is explained in the following section: Bug properties and workflow.

## Milestone delivery protocol
Once a determined task is completed the developer will must inform of it via the TESTING board in HacknPlan, there it will be needed the requirements established by the QA team and each leads of other areas to be approved.
![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/QA%20Plan/HackNPlan.PNG)
### Design task requirements
![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/QA%20Plan/Grid1.PNG)
### Art task requirements
![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/QA%20Plan/Grid2.PNG)
### Code Requirements
![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/QA%20Plan/Grid3.PNG)
### UI requirements
![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/QA%20Plan/Grid3.PNG)

## Alpha and Beta testing

* ### Alpha:
This will be the first full interactable and playable experience of the game, it will contain new features that will be tested. 

The core module/mechanic is somewhat usable. A rudimentary basis that can be used only via command line or scripts. Important: the features implemented in the Alpha won’t be locked-up, they will be predisposed to possibles changes in future.
The Alpha should have the necessary assets to make playable the game, it doesn’t need aesthetics props or assets that doesn't have functionalities involved.

During the Alpha release it will be submitted to an internal process of testing, members of the group will be who play and test the game to find dysfunctional functionalities, bugs or possibles errors. This members will try catch majority of the problems by putting the software through all scenarios they can make and try any combination of inputs to coax the software into an error. If a feature fails alpha testing, changes are done and it repeats the tests until the feature passes.

* ### Beta:
Main features and functionalities will be locked down. All elements, assets, props and functionalities are working and will be tested in the Beta.

This process will mainly consist in a broken game: the game at the polished version with all mechanics and dynamics implemented to approach all types of bugs and dysfunctionalities.In beta testing, the task is more of polishing the program so that it works nicely for everyone rather than ensuring that it actually works. Problems are then patched prior to the release of the final version of the software.

The public of the game will get to play the game and it will be submitted to a stress testing process. The QA department will take control in the possible differents techniques of testing with possible target users.

## Bug properties and workflow
This will be the document that contains the process to determine and inform about a bug or error in the development of the game.
![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/QA%20Plan/BugReport.PNG)

## Software used in Mythology parade
The software the team needs heavily depends on their role in the team, the software will be structured as following:
### Code:
* Visual Studio
* Draw.io


### Art:
* Photoshop
* Procreate
* Tiled
* Adobe Illustrator
* Audacity



### QA:
* Google Docs
* Visual Studio


### UI:
* Photoshop
* Draw.io
* Adobe Illustrator



### Management:
* HacknPlan
* Slack
* Google Calendar

### Design:
* Google Docs
* Photoshop

![](https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/QA%20Plan/Programs.PNG)