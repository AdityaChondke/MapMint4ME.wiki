# Augmented Reality Support to MapMint4ME Example:

The first thing that we need to make sure before using any AR feature on a mobile device is the **support** of [ARCore](https://developers.google.com/ar/discover/) library on the device. There are a limited number of devices presently with ARCore support here is a list of [ARCore Supported Devices](https://developers.google.com/ar/discover/supported-devices).
Understanding the working and develop using ARCore some [Fundamental concepts of ARCore](https://developers.google.com/ar/discover/concepts) must be studied. ARCore enables experiences that can make virtual content appear to rest on real surfaces or be attached to real-world locations. 
If the device doesn't have an ARCore support then the app can be tested through Android Emulator in Android Studio. There are a few basic requirements and steps to add [AR support to Android Emulator](https://wiki.osgeo.org/wiki/GSoC_2019_Adding_Augmented_Reality_(AR)_support_to_the_MapMint4ME_Android_Application#Week_9_-_12_.28_22th_July_-_19th_August.29)

There are 3 new Augmented Reality functionalities added to MapMint4ME following is an example:

## AR Drawing:
AR Drawing allows the user to draw white lines in 3d space. Open AR Drawing by clicking the button in the Edit window. 

<p align="center">
<img src="https://github.com/AdityaChondke/MapMint4ME/blob/imagesrc/images/Com2.jpg" width="400" height="700" >
</p>


<p align="center">
<img src="https://github.com/AdityaChondke/MapMint4ME/blob/imagesrc/images/Drawset.jpg" width="400" height="700" >
</p>

#### Tap on the clear icon to clean everything drawn from the start of the session and click on undo to remove one step

<p align="center">
<img src="https://github.com/AdityaChondke/MapMint4ME/blob/imagesrc/images/Drawclear.jpg" width="400" height="700" >
</p>


<p align="center">
<img src="https://github.com/AdityaChondke/MapMint4ME/blob/imagesrc/images/DrawTest.jpg" width="400" height="700" >
</p>


## AR Drawing Video Link: 

Here is a video link tutorial of using [AR Draw](https://drive.google.com/file/d/19m8A9UESSnDR57iqy1tlLm1gcvI464cb/view?usp=sharing) 


## Cloud Anchor:
  
 Cloud Anchors gives you the ability to create AR apps that share a common frame-of-reference, enabling multiple users to place virtual content in the same real-world location. Cloud Anchor uses Firebase to store references of the anchor id generated. The Anchor Id's are long and impossible to remember so an anchor room code is generated for each anchor id and the user just have remembered the anchor 

<p align="center">
<img src="https://github.com/AdityaChondke/MapMint4ME/blob/imagesrc/images/Com1.jpg" width="400" height="700" >
</p>

#### Open Edit option on the home page of MapMint4ME



<p align="center">
<img src="https://github.com/AdityaChondke/MapMint4ME/blob/imagesrc/images/Com2.jpg" width="400" height="700" >
</p>

#### Select Cloud Anchor Button to launch CloudAnchor activity:

It detects the surface and shows a dotted pattern over the surface detected.


<p align="center">
<img src="https://github.com/AdityaChondke/MapMint4ME/blob/imagesrc/images/CA1.jpg" width="400" height="700" >
</p>


#### Tap on the screen to place an object over the plane and generate cloud Anchor Id:

<p align="center">
<img src="https://github.com/AdityaChondke/MapMint4ME/blob/imagesrc/images/CASS.jpg" width="400" height="700" >
</p>

#### Cloud Anchor generated and shown as Toast and stored to Google Firebase:

<p align="center">
<img src="https://github.com/AdityaChondke/MapMint4ME/blob/imagesrc/images/Firebase.png" width="1200" height="600" >
</p>


### To Resolve Saved Anchor:

To resolve the saved anchor enter Anchor room code on the edit text at the right top corner of the screen and click resolve button.
If the Anchor room code is available over the Firebase then it's loaded else an error toast is shown

<p align="center">
<img src="https://github.com/AdityaChondke/MapMint4ME/blob/imagesrc/images/CA4.jpg" width="400" height="700" >
</p>

<p align="center">
<img src="https://github.com/AdityaChondke/MapMint4ME/blob/imagesrc/images/CAS.jpg" width="400" height="700" >
</p>



## Cloud Anchor Video Link: 

Here are video link tutorial of using Cloud Anchor [Creating Anchor](https://drive.google.com/file/d/1l7CM7cM0lg0X7rldtdVB-aOLPxkX_EGm/view?usp=sharing) and [Resolving Anchor](https://drive.google.com/open?id=1tpPIiwm1KBApgETnm0Yx9XuKy-KMO5we)


## AR Scale:

Add functionality of measuring distance in realtime using an Augmented Reality ruler. The feature added can measure distance in horizontal along the plane detected or perpendicular to the surface detected.

Tap on the screen to place a cube on the node points. The selected cube will be shown in pink color and the unselected cube will be shown in green color.

<p align="center">
<img src="https://github.com/AdityaChondke/MapMint4ME/blob/imagesrc/images/Com2.jpg" width="400" height="700" >
</p>

<p align="center">
<img src="https://github.com/AdityaChondke/MapMint4ME/blob/imagesrc/images/Scale.jpg" width="400" height="700" >
</p>

## AR Scale Video Link: 

Here is a video link tutorial of using [AR Scale](https://drive.google.com/file/d/1DN2euuZlaci0b15xJjxx9j2NzUTqZmVV/view?usp=sharing)