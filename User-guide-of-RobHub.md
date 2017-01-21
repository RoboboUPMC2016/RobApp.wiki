# Robhub social network user guide
University project carried out in purpose of the UE GPSTL 2016/2017.
** 
## **Summary**
###  1. Introduction
###  2. Connection interface
####    A. Sign in
####    B. Sign up
###  3. Home Page
###  4. Description of behaviour
####    A. Java code of behavour
####    B. Video of behavour
####    C. The QR code of behavour
###  5. Add behavour

###  1. Introduction

This manual is intended to provide a detailed description of the user / machine interface to the different users of RobHub. This manual can be effective when using RobHub to quickly find the features of the site you are looking for.
The purpose of the RobHub project is to create a web application to share the behaviors of the ROBOBO robo (Java code, Video, QRcode), allowing users to vote, chat and download these behaviors. The user creates behaviors for his robot through a framework, and then using RobHub he can publish the java code of the behavior. This site is important because it allows a rapid evolution to the creation of the behaviors of ROBOBO in meeting a committee of developers interested by the idea.
This project works in parallel with three other projects, the first is the behavior framework [RobDev] (https://github.com/RoboboUPMC2016/RobDev). It is by using this framework that behaviors must be created.
The second project is the android application [RobApp] (https://github.com/RoboboUPMC2016/RobApp/wiki). RobApp allows to use its behaviors on smatphones to test them with ROBOBO.
The last project is [RobDex] (https://github.com/RoboboUPMC2016/RobDex), this project is more internal than others and its use and hidden to users. RobDex allows compiling the behaviors to have an executable file and that can be loaded dynamically from the application.

###  1. Connection interface

The connection interfaces are the different HMIs of our authentication system, which allows registration for new users or the connection if we have already an account.

####   A. Signin

![signin](https://cloud.githubusercontent.com/assets/22613169/22176247/db18dc64-dffd-11e6-87d0-3699961a9761.png)

This interface allows the various users already joining with RobHub to access the RobHub homepage.


####   B. Signup

![signup](https://cloud.githubusercontent.com/assets/22613169/22176261/55b0a146-dffe-11e6-927a-58e195ddb328.png)

This interface allows users to register for the first time on the social network RobHub by indicating their nickname, surname and first name and password which will be used to authenticate each use of RobHub.

###  3. Home page


![page de comportements](https://cloud.githubusercontent.com/assets/22613169/22176539/06bdfd70-e005-11e6-93fd-9f6ca5dcfca5.png)
![page de comportementsnoir](https://cloud.githubusercontent.com/assets/22613169/22176540/099db6de-e005-11e6-8c3c-24c97b3bbdab.png)

This graphical interface contains a list of the behaviors of ROBOBO already ready to be downloaded.
A description of the various projects related to RobHub (RobApp, RobDex, RobDev).
For the various button at the top of the page:

1. Add behavior: Allows redirection to the Addbehavour page which allows to add a new behavior and publish it in the home page.

2. Loug out: Allows the disconnection of a user from his private space in the site.

3. OkOk: Is the example of a behavior already developed, a click on this icon will redirect you to a page that contains the details of the behavior.

###  4. Description of behaviour

After clicking on the icon of a behavior of choice, one finds a detailed description on this behavior:

####   A. Java code of behavour

![codejava](https://cloud.githubusercontent.com/assets/22613169/22176702/15db4cd8-e008-11e6-95da-12a8cf95e377.png)

This interface gives the java code that can be downloaded with two .java or .dex extension depending on your needs.

####   B. Video of behavour

![page de comportementvideos](https://cloud.githubusercontent.com/assets/22613169/22176764/0e09d9c4-e009-11e6-8e69-44c327f33f5d.png)

This interface allows to see the videos relative to the behavior.

####   C. The QR code of behavour

![pade de comportementqrcode](https://cloud.githubusercontent.com/assets/22613169/22176801/d136bf16-e009-11e6-90d3-d008b9259d99.png)

This interface allows to have the behavior QRcode.

###  5. Add behavour


![addbehavour](https://cloud.githubusercontent.com/assets/22613169/22176849/94634af4-e00a-11e6-9b4f-2e2e62eee07d.png)

This interface is made to allow the user of RobHub to add their behaviors developed in the social network.

1.Label: This is the name of the behavior

2.Description: This is the description of the behavior

3.Behavourfile.java: Indicates that the behavior that should be downloaded should take the .java extension.

4.Browse: Button to find the file you want to download.

5.Add: Button let the addition of the behavior to RobHub
























   